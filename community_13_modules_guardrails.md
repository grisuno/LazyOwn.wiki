# modules/guardrails

*Community 13 | 47 files | cohesion 0.46*

## Definition

This community groups 47 file(s) rooted at `tests` with dominant language py (cohesion 0.46). Central symbols: `AddonCreatorConfig`, `AddonDraft`, `AddonHotReloader`, `AddonStore`, `AddonValidationError`, `AddonValidator`, `AddonYamlRenderer`, `AdvisoryLedger`. Core file: [`cli/cli_enhancements.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py) (69 symbols). Documented purpose: CLI enhancement primitives for the LazyOwn interactive shell.  This module exposes SOLID, framework-agnostic building blocks used by the ``cli/commands/audit.py.

## Files

### `tests` (17 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_addon_args.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_addon_args.py) | py | testing | 31 | yes |
| [`tests/test_addon_args_contract.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_addon_args_contract.py) | py | testing | 14 | yes |

### `modules/guardrails` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/guardrails/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guardrails/__init__.py) | py | utility | 0 | yes |
| [`modules/guardrails/advisories.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guardrails/advisories.py) | py | utility | 15 | yes |

### `cli` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/cli_enhancements.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py) | py | utility | 69 | yes |
| [`cli/command_registration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/command_registration.py) | py | utility | 13 | yes |

### `skills/mcp_tools` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/create_param.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/create_param.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/delete_param.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/delete_param.py) | py | utility | 1 | yes |

### `core` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/addon_args.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/addon_args.py) | py | utility | 7 | yes |
| [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py) | py | utility | 17 | yes |

### `sdk` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`sdk/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/__init__.py) | py | utility | 0 | yes |
| [`sdk/errors.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/errors.py) | py | utility | 4 | yes |

### `cli/commands` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/audit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/audit.py) | py | utility | 16 | yes |
| [`cli/commands/params_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/params_ops.py) | py | utility | 2 | yes |

### `poc_tui` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`poc_tui/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/poc_tui/config.py) | py | infrastructure | 11 | yes |
| [`poc_tui/plugin_loader.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/poc_tui/plugin_loader.py) | py | infrastructure | 21 | yes |

### `sdk/lazymode` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`sdk/lazymode/_bootstrap.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/lazymode/_bootstrap.py) | py | infrastructure | 4 | yes |
| [`sdk/lazymode/index.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/lazymode/index.py) | py | utility | 4 | yes |

### `lazyc2` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/addon_creator.py) | py | utility | 39 | yes |

### `modules` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/lazy_exploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_exploit.py) | py | utility | 21 | yes |

*... and 27 more files in this community.*


## Key Symbols

- `PayloadProvider` (class, [`cli/cli_enhancements.py:40`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L40)) `class PayloadProvider(Protocol)` - Read-only view onto `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/payload.json)` style configuration.
- `get` (method, [`cli/cli_enhancements.py:43`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L43)) `def get(self, key, default)`
- `keys` (method, [`cli/cli_enhancements.py:44`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L44)) `def keys(self)`
- `CommandLister` (class, [`cli/cli_enhancements.py:47`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L47)) `class CommandLister(Protocol)` - Source of command metadata for indexing / fuzzy matching.
- `commands` (method, [`cli/cli_enhancements.py:50`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L50)) `def commands(self)`
- `TerminalIO` (class, [`cli/cli_enhancements.py:53`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L53)) `class TerminalIO(Protocol)` - Minimal duck-typed prompt/print pair so tests can fake it.
- `prompt` (method, [`cli/cli_enhancements.py:56`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L56)) `def prompt(self, message, default)`
- `emit` (method, [`cli/cli_enhancements.py:57`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L57)) `def emit(self, line)`
- `CommandInfo` (class, [`cli/cli_enhancements.py:61`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L61)) `class CommandInfo` - Lightweight description of a shell command.
- `FuzzyMatch` (class, [`cli/cli_enhancements.py:75`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L75)) `class FuzzyMatch` - A scored fuzzy match against a CommandInfo.
- `FuzzyCommandIndex` (class, [`cli/cli_enhancements.py:83`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L83)) `class FuzzyCommandIndex` - Search a command catalogue with token-aware fuzzy matching.
- `__init__` (method, [`cli/cli_enhancements.py:91`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L91)) `def __init__(self, source)`
- `search` (method, [`cli/cli_enhancements.py:94`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L94)) `def search(self, query, limit)` - Return the top ``limit`` matches ordered by descending score.
- `_score` (method, [`cli/cli_enhancements.py:109`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L109)) `def _score(info, q)`
- `CompletionResult` (class, [`cli/cli_enhancements.py:138`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L138)) `class CompletionResult` - A single tab-completion suggestion.
- `PayloadAwareCompleter` (class, [`cli/cli_enhancements.py:145`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L145)) `class PayloadAwareCompleter` - Suggest values from `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/payload.json)` for context-sensitive arguments.
- `__init__` (method, [`cli/cli_enhancements.py:164`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L164)) `def __init__(self, payload, addon_lister, plugin_lister, credential_lister)`
- `complete` (method, [`cli/cli_enhancements.py:176`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L176)) `def complete(self, command, partial)` - Return suggestions for ``partial`` given the leading ``command``.
- `_suggest_payload_keys` (method, [`cli/cli_enhancements.py:196`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L196)) `def _suggest_payload_keys(self, partial)`
- `_suggest_targets` (method, [`cli/cli_enhancements.py:202`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L202)) `def _suggest_targets(self, partial)`
- `_suggest_wordlist_keys` (method, [`cli/cli_enhancements.py:213`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L213)) `def _suggest_wordlist_keys(self, partial)`
- `_suggest_addons` (method, [`cli/cli_enhancements.py:221`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L221)) `def _suggest_addons(self, partial)`
- `_suggest_plugins` (method, [`cli/cli_enhancements.py:224`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L224)) `def _suggest_plugins(self, partial)`
- `_suggest_credentials` (method, [`cli/cli_enhancements.py:227`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L227)) `def _suggest_credentials(self, partial)`
- `AliasResolver` (class, [`cli/cli_enhancements.py:234`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L234)) `class AliasResolver(ABC)` - Resolves alias templates into executable command strings.
- `expand` (method, [`cli/cli_enhancements.py:238`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L238)) `def expand(self, alias_name, raw_template, payload)` - Return the alias rendered against the current payload.
- `DynamicAliasResolver` (class, [`cli/cli_enhancements.py:242`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L242)) `class DynamicAliasResolver(AliasResolver)` - Resolve placeholders at execution time, not at shell load.
- `expand` (method, [`cli/cli_enhancements.py:255`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L255)) `def expand(self, alias_name, raw_template, payload)`
- `_sub` (function, [`cli/cli_enhancements.py:256`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L256)) `def _sub(m)`
- `HotReloader` (class, [`cli/cli_enhancements.py:270`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py#L270)) `class HotReloader(ABC)` - Notify subscribers when a watched directory changes.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 88
- Cross-boundary resolved imports (EXTRACTED): 148

## Connections

- [EXTRACTED] depends_on community 7 <-> 13 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports modules/guardrails/__init__.py.
- [EXTRACTED] depends_on community 8 <-> 13 (strength 0.9): Extracted import edge crosses communities: cli/assign.py imports core/payload_schema.py.
- [EXTRACTED] depends_on community 13 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/command_registration.py imports modules/__init__.py.
- [EXTRACTED] depends_on community 13 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/command_registration.py imports cli/exploration.py.
- [EXTRACTED] depends_on community 13 <-> 6 (strength 0.9): Extracted import edge crosses communities: cli/command_registration.py imports core/safe_exec.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/banner_config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py) via `subprocess` (3 hops)
- [cycle] [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py) -> [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py)
- [cycle] [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py) -> [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py)

## Open Questions

- Can the cycle [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py) -> [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py) be broken with an interface?
- What would break if the most connected file in modules/guardrails changed?
- Should modules/guardrails be split, given cohesion 0.46?

## Sources

- [`cli/cli_enhancements.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/cli_enhancements.py)
- [`cli/command_registration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/command_registration.py)
- [`cli/commands/audit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/audit.py)
- [`cli/commands/params_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/params_ops.py)
- [`cli/orchestrator_assets_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/orchestrator_assets_common.py)
- [`cli/orchestrator_assets_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/orchestrator_assets_config.py)
- [`cli/orchestrator_assets_tabs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/orchestrator_assets_tabs.py)
- [`core/addon_args.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/addon_args.py)
- [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py)
- [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py)
- [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/addon_creator.py)
- [`modules/guardrails/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guardrails/__init__.py)
- [`modules/guardrails/advisories.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guardrails/advisories.py)
- [`modules/guardrails/budget.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guardrails/budget.py)
- [`modules/guardrails/checkpoints.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guardrails/checkpoints.py)
- [`modules/guardrails/contracts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guardrails/contracts.py)
- [`modules/guardrails/harness.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/guardrails/harness.py)
- [`modules/lazy_exploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_exploit.py)
- [`poc_tui/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/poc_tui/config.py)
- [`poc_tui/plugin_loader.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/poc_tui/plugin_loader.py)
- *... and 27 more*
