# cli

*Community 3 | 149 files | cohesion 0.54*

## Definition

This community groups 149 file(s) rooted at `tests` with dominant language py (cohesion 0.54). Central symbols: `A`, `AddonCatalog`, `AddonEntry`, `AddonHotReloader`, `AddonInfo`, `AddonRegistry`, `AliasResolver`, `As`. Core file: [`static/js/html2pdf.bundle.min.js`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/static/js/html2pdf.bundle.min.js) (738 symbols). Documented purpose: LazyOwn CLI infrastructure.  Tier 2 introduces a declarative, modular layer above `[`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyown.py)`:  - `[`cli/aliases.yaml`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/aliases.yaml)` and :func:`cli.aliases.load_aliases` p.

## Files

### `tests` (49 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_askpass.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_askpass.py) | py | testing | 5 | yes |
| [`tests/test_autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_autosuggest.py) | py | testing | 41 | yes |

### `cli` (43 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/__init__.py) | py | utility | 0 | yes |
| [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/aliases.py) | py | utility | 8 | yes |

### `static/js` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`static/js/3d-force-graph-1.73.4.min.js`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/static/js/3d-force-graph-1.73.4.min.js) | js | utility | 176 | yes |
| [`static/js/bootstrap-4.5.2.min.js`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/static/js/bootstrap-4.5.2.min.js) | js | infrastructure | 7 | yes |

### `core` (12 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/__init__.py) | py | utility | 0 | yes |
| [`core/command_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/command_bridge.py) | py | utility | 9 | yes |

### `modules` (11 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/CVE-2023-28432.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/CVE-2023-28432.py) | py | utility | 3 | no |

### `cli/commands` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/audit.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/audit.py) | py | utility | 16 | yes |

### `poc_tui` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`poc_tui/__main__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/poc_tui/__main__.py) | py | utility | 0 | yes |

### `skills/mcp_tools` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/command_next.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/command_next.py) | py | utility | 1 | yes |

### `.` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyown.py) | py | utility | 88 | yes |

### `contrib/legacy` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazyhoneypot.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/contrib/legacy/lazyhoneypot.py) | py | utility | 15 | yes |

### `gyms/docker/php2shell/src` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`gyms/docker/php2shell/src/info.php`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/gyms/docker/php2shell/src/info.php) | php | utility | 0 | no |

### `lazyc2` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/state.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/state.py) | py | utility | 0 | yes |

### `lazyown-docker` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyown-docker/init.sh`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyown-docker/init.sh) | sh | utility | 0 | no |

### `scripts` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`scripts/key.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/scripts/key.py) | py | utility | 1 | no |

### `scripts/devtools` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`scripts/devtools/command_audit.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/scripts/devtools/command_audit.py) | py | utility | 4 | yes |

### `static/hexabot` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`static/hexabot/hexabot-spinner.js`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/static/hexabot/hexabot-spinner.js) | js | utility | 24 | no |

*... and 129 more files in this community.*


## Key Symbols

- `_SafeFormatDict` (class, [`cli/aliases.py:29`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/aliases.py#L29)) `class _SafeFormatDict(dict)` - ``str.format_map`` source that returns ``""`` for missing/None values.
- `__missing__` (method, [`cli/aliases.py:32`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/aliases.py#L32)) `def __missing__(self, key)`
- `__getitem__` (method, [`cli/aliases.py:35`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/aliases.py#L35)) `def __getitem__(self, key)`
- `_substitute` (function, [`cli/aliases.py:42`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/aliases.py#L42)) `def _substitute(template, payload)` - Render ``template`` against ``payload`` placeholders.
- `template_placeholders` (function, [`cli/aliases.py:56`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/aliases.py#L56)) `def template_placeholders(template)` - Return the ``{name}`` placeholders referenced by ``template``.
- `empty_placeholders` (function, [`cli/aliases.py:72`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/aliases.py#L72)) `def empty_placeholders(template, context)` - Return placeholders whose rendered value against ``context`` is empty.
- `alias_with_trailing_args` (function, [`cli/aliases.py:77`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/aliases.py#L77)) `def alias_with_trailing_args(expanded, original)` - Append the operator's trailing arguments to an expanded alias.
- `load_aliases` (function, [`cli/aliases.py:100`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/aliases.py#L100)) `def load_aliases(payload, path, lazy)` - Return the cmd2 alias map.
- `apply_assign` (function, [`cli/assign.py:42`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/assign.py#L42)) `def apply_assign(params, key, value)` - Validate, mutate and persist a single payload assignment.
- `SuggestionContext` (class, [`cli/autosuggest.py:50`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L50)) `class SuggestionContext` - Inputs available to every suggestion provider.
- `Suggestion` (class, [`cli/autosuggest.py:71`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L71)) `class Suggestion` - One next-command suggestion with its rationale.
- `SuggestionProvider` (class, [`cli/autosuggest.py:92`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L92)) `class SuggestionProvider(Protocol)` - Provider contract: examine context, return one suggestion or ``None``.
- `suggest` (method, [`cli/autosuggest.py:95`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L95)) `def suggest(self, context)`
- `CompositeProvider` (class, [`cli/autosuggest.py:98`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L98)) `class CompositeProvider` - Aggregator that returns the highest-scoring suggestion across providers.
- `__init__` (method, [`cli/autosuggest.py:105`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L105)) `def __init__(self, providers)` - Store the provider chain.
- `suggest` (method, [`cli/autosuggest.py:115`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L115)) `def suggest(self, context)` - Return the best suggestion across the chain, or ``None``.
- `KillChainProvider` (class, [`cli/autosuggest.py:134`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L134)) `class KillChainProvider` - Provider backed by the static kill-chain adjacency map.
- `__init__` (method, [`cli/autosuggest.py:143`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L143)) `def __init__(self, chain, phase_priority)` - Configure the provider.
- `suggest` (method, [`cli/autosuggest.py:162`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L162)) `def suggest(self, context)` - Return the first unseen adjacency, or phase fallback, or ``None``.
- `GraphProvider` (class, [`cli/autosuggest.py:189`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L189)) `class GraphProvider` - Provider backed by the graphify knowledge-graph advisor.
- `__init__` (method, [`cli/autosuggest.py:197`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L197)) `def __init__(self, advisor)` - Configure the provider.
- `suggest` (method, [`cli/autosuggest.py:221`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L221)) `def suggest(self, context)` - Query the advisor and adapt the top result to a :class:`Suggestion`.
- `AutoSuggestEngine` (class, [`cli/autosuggest.py:245`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L245)) `class AutoSuggestEngine` - Stateful holder for the active ghost-text suggestion.
- `__init__` (method, [`cli/autosuggest.py:254`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L254)) `def __init__(self, provider)` - Store the provider and enabled flag.
- `enabled` (method, [`cli/autosuggest.py:270`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L270)) `def enabled(self)` - Whether the engine refreshes suggestions on each command.
- `set_enabled` (method, [`cli/autosuggest.py:274`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L274)) `def set_enabled(self, value)` - Toggle the engine without losing the provider chain.
- `current` (method, [`cli/autosuggest.py:284`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L284)) `def current(self)` - Return the suggestion last computed, or ``None`` when cleared.
- `clear` (method, [`cli/autosuggest.py:288`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L288)) `def clear(self)` - Drop the active suggestion (called after accept or abort).
- `refresh` (method, [`cli/autosuggest.py:292`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L292)) `def refresh(self, context)` - Recompute the suggestion from the provider chain.
- `accept` (method, [`cli/autosuggest.py:309`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py#L309)) `def accept(self)` - Return the active command string and clear the suggestion.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 653
- Cross-boundary resolved imports (EXTRACTED): 357

## Connections

- [EXTRACTED] depends_on community 3 <-> 9 (strength 0.9): Extracted import edge crosses communities: cli/aliases.py imports core/config.py.
- [EXTRACTED] depends_on community 3 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/chain_prompt.py imports utils.py.
- [EXTRACTED] depends_on community 3 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/command_form.py imports cli/commands/containers.py.
- [EXTRACTED] depends_on community 7 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/commands/command_and_control.py imports cli/aliases.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/banner_config.py) -> [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/palette.py) via `subprocess` (2 hops)
- [layer strict] [`tests/test_core_defaults.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_core_defaults.py) (testing) -> [`lazyc2/blueprints/api.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/blueprints/api.py) (presentation)
- [layer strict] [`tests/test_exploration_and_addons.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_exploration_and_addons.py) (testing) -> [`cli/exploration_view.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/exploration_view.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/help_ui.py) (presentation)
- [layer strict] [`tests/test_help_ui_command_set.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_help_ui_command_set.py) (testing) -> [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/help_ui.py) (presentation)
- [dataflow UNCHECKED_ALLOC] [`contrib/legacy/lazyhoneypot.py:181`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/contrib/legacy/lazyhoneypot.py#L181) `main` `server`: Result of allocator stored in `server` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`modules/exp.c:218`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/exp.c#L218) `spray_keyring_list_overwrite_purpose` `id_buffer`: Result of allocator stored in `id_buffer` is never checked against NULL.
- [dataflow DEAD_STORE] [`modules/exp.c:274`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/exp.c#L274) `awake_partial_keys` `keylen`: `keylen` assigned at line 274 but never read afterwards.
- [dataflow UNCHECKED_ALLOC] [`modules/exp.c:313`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/exp.c#L313) `unshare_setup` `temp`: Result of allocator stored in `temp` is never checked against NULL.

## Open Questions

- Why do 11 file(s) lack file-level docs (e.g. [`gyms/docker/php2shell/src/info.php`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/gyms/docker/php2shell/src/info.php))? What purpose do they serve?
- What would break if the most connected file in cli changed?
- Should cli be split, given cohesion 0.54?

## Sources

- [`cli/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/__init__.py)
- [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/aliases.py)
- [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/assign.py)
- [`cli/autosuggest.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest.py)
- [`cli/autosuggest_shell.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/autosuggest_shell.py)
- [`cli/chain_mode.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/chain_mode.py)
- [`cli/chain_prompt.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/chain_prompt.py)
- [`cli/cli_enhancements.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/cli_enhancements.py)
- [`cli/command_chain.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/command_chain.py)
- [`cli/command_chaining.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/command_chaining.py)
- [`cli/command_explorer.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/command_explorer.py)
- [`cli/command_form.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/command_form.py)
- [`cli/commands/audit.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/audit.py)
- [`cli/commands/diagnostics.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/diagnostics.py)
- [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/help_ui.py)
- [`cli/commands/phishing_wizard.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/phishing_wizard.py)
- [`cli/commands/session_ops.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/session_ops.py)
- [`cli/config_status.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/config_status.py)
- [`cli/contextual_help.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/contextual_help.py)
- [`cli/doctor.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/doctor.py)
- *... and 129 more*
