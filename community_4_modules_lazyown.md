# modules: lazyown

*Community 4 | 151 files | cohesion 0.41*

## Definition

This community groups 151 file(s) rooted at `tests` with dominant language py (cohesion 0.41). Central symbols: `AESdecrypt`, `AESencrypt`, `AddonCreatorConfig`, `AddonDraft`, `AddonHotReloader`, `AddonStore`, `AddonValidationError`, `AddonValidator`. Core file: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/lazyown.py) (125 symbols). Documented purpose: Declarative cmd2 alias loader.  Reads `[`cli/aliases.yaml`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/aliases.yaml)` and substitutes ``{name}`` placeholders against a payload dict (typically loaded from `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/payload.json).

## Files

### `tests` (57 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_aes_key_propagation.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_aes_key_propagation.py) | py | testing | 12 | yes |
| [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/tests/test_api_authz.py) | py | testing | 48 | yes |

### `modules` (26 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/askpass.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/askpass.py) | py | utility | 7 | yes |
| [`modules/auto_purple.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_purple.py) | py | utility | 40 | yes |

### `core` (18 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/__init__.py) | py | utility | 0 | yes |
| [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/api_authz.py) | py | presentation | 31 | yes |

### `cli` (10 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/aliases.py) | py | utility | 8 | yes |
| [`cli/auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py) | py | utility | 13 | yes |

### `skills/mcp_tools` (10 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/create_param.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/skills/mcp_tools/create_param.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/delete_param.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/skills/mcp_tools/delete_param.py) | py | utility | 1 | yes |

### `cli/commands` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/audit.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/audit.py) | py | utility | 16 | yes |

### `.` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`discord_c2.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/discord_c2.py) | py | utility | 21 | no |

### `sdk/lazymode` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/sdk/lazymode/__init__.py) | py | utility | 0 | yes |

### `sdk` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`sdk/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/sdk/__init__.py) | py | utility | 0 | yes |

### `lazyc2/blueprints` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/blueprints/api.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/lazyc2/blueprints/api.py) | py | presentation | 10 | yes |

### `modules/sinks` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/sinks/beacon_dispatch.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/sinks/beacon_dispatch.py) | py | utility | 3 | yes |

### `scripts/devtools` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`scripts/devtools/command_audit.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/scripts/devtools/command_audit.py) | py | utility | 4 | yes |

### `lazyc2` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/lazyc2/addon_creator.py) | py | utility | 39 | yes |

### `modules/loop` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_lazymode.py) | py | utility | 12 | yes |

### `skills` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/lazyown_mcp_opencode.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/skills/lazyown_mcp_opencode.py) | py | utility | 6 | yes |

*... and 131 more files in this community.*


## Key Symbols

- `_SafeFormatDict` (class, [`cli/aliases.py:29`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/aliases.py#L29)) `class _SafeFormatDict(dict)` - ``str.format_map`` source that returns ``""`` for missing/None values.
- `__missing__` (method, [`cli/aliases.py:32`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/aliases.py#L32)) `def __missing__(self, key)`
- `__getitem__` (method, [`cli/aliases.py:35`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/aliases.py#L35)) `def __getitem__(self, key)`
- `_substitute` (function, [`cli/aliases.py:42`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/aliases.py#L42)) `def _substitute(template, payload)` - Render ``template`` against ``payload`` placeholders.
- `template_placeholders` (function, [`cli/aliases.py:56`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/aliases.py#L56)) `def template_placeholders(template)` - Return the ``{name}`` placeholders referenced by ``template``.
- `empty_placeholders` (function, [`cli/aliases.py:72`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/aliases.py#L72)) `def empty_placeholders(template, context)` - Return placeholders whose rendered value against ``context`` is empty.
- `alias_with_trailing_args` (function, [`cli/aliases.py:77`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/aliases.py#L77)) `def alias_with_trailing_args(expanded, original)` - Append the operator's trailing arguments to an expanded alias.
- `load_aliases` (function, [`cli/aliases.py:100`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/aliases.py#L100)) `def load_aliases(payload, path, lazy)` - Return the cmd2 alias map.
- `AutoCryptoConfig` (class, [`cli/auto_crypto.py:48`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L48)) `class AutoCryptoConfig` - Centralised configuration for automatic session encryption.
- `AutoCryptoEngine` (class, [`cli/auto_crypto.py:77`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L77)) `class AutoCryptoEngine` - Encrypt and decrypt sensitive session files with a derived key.
- `__init__` (method, [`cli/auto_crypto.py:85`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L85)) `def __init__(self, config)`
- `enabled` (method, [`cli/auto_crypto.py:90`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L90)) `def enabled(self)` - Whether the engine performs any I/O.
- `is_encrypted` (method, [`cli/auto_crypto.py:95`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L95)) `def is_encrypted(self)` - Check whether session data appears encrypted.
- `encrypt_session` (method, [`cli/auto_crypto.py:124`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L124)) `def encrypt_session(self)` - Encrypt all protected session files.
- `decrypt_session` (method, [`cli/auto_crypto.py:174`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L174)) `def decrypt_session(self)` - Decrypt all protected session files.
- `has_password` (method, [`cli/auto_crypto.py:239`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L239)) `def has_password(self)` - Return True when the configured provider yields a password now.
- `_get_password` (method, [`cli/auto_crypto.py:251`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L251)) `def _get_password(self)`
- `_load_or_create_salt` (method, [`cli/auto_crypto.py:260`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L260)) `def _load_or_create_salt(self)`
- `_derive_key` (method, [`cli/auto_crypto.py:291`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L291)) `def _derive_key(password, salt)`
- `build_password_provider_from_cli_login` (function, [`cli/auto_crypto.py:297`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L297)) `def build_password_provider_from_cli_login()` - Return a password provider that reads the CLI login session.
- `_provider` (function, [`cli/auto_crypto.py:310`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py#L310)) `def _provider()`
- `PayloadProvider` (class, [`cli/cli_enhancements.py:40`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/cli_enhancements.py#L40)) `class PayloadProvider(Protocol)` - Read-only view onto `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/payload.json)` style configuration.
- `get` (method, [`cli/cli_enhancements.py:43`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/cli_enhancements.py#L43)) `def get(self, key, default)`
- `keys` (method, [`cli/cli_enhancements.py:44`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/cli_enhancements.py#L44)) `def keys(self)`
- `CommandLister` (class, [`cli/cli_enhancements.py:47`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/cli_enhancements.py#L47)) `class CommandLister(Protocol)` - Source of command metadata for indexing / fuzzy matching.
- `commands` (method, [`cli/cli_enhancements.py:50`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/cli_enhancements.py#L50)) `def commands(self)`
- `TerminalIO` (class, [`cli/cli_enhancements.py:53`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/cli_enhancements.py#L53)) `class TerminalIO(Protocol)` - Minimal duck-typed prompt/print pair so tests can fake it.
- `prompt` (method, [`cli/cli_enhancements.py:56`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/cli_enhancements.py#L56)) `def prompt(self, message, default)`
- `emit` (method, [`cli/cli_enhancements.py:57`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/cli_enhancements.py#L57)) `def emit(self, line)`
- `CommandInfo` (class, [`cli/cli_enhancements.py:61`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/cli_enhancements.py#L61)) `class CommandInfo` - Lightweight description of a shell command.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 622
- Cross-boundary resolved imports (EXTRACTED): 638

## Connections

- [EXTRACTED] depends_on community 8 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/__init__.py imports cli/aliases.py.
- [EXTRACTED] depends_on community 9 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/assign.py imports core/payload_schema.py.
- [EXTRACTED] depends_on community 4 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/auto_crypto.py imports core/logging.py.
- [EXTRACTED] depends_on community 3 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/banner_config.py imports core/parsers.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/banner_config.py) -> [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/parsers.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/banner_config.py) -> [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/cli_auth.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/banner_config.py) -> [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/engagement_hooks.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/banner_config.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/banner_config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) via `subprocess` (3 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/banner_config.py) -> [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/validators.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/banner_config.py) -> [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/param_registry.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/banner_config.py) -> [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/host_policy.py) via `subprocess` (5 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/banner_config.py) -> [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/crypto.py) via `subprocess` (5 hops)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/hub.py) -> [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/engine_mediator.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/autonomous_exploit_engine.py) -> [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/db.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/hub.py) -> [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/engine_mediator.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/autonomous_exploit_engine.py) -> [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/db.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/hub.py) -> [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/engine_mediator.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/autonomous_exploit_engine.py) -> [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/atomic_exploit_bridge.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/hub.py) -> [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/engine_mediator.py) -> [`modules/reactive_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/reactive_engine.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_registry.py) -> [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_cli_bridge.py) -> [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/killchain.py) -> [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/world_model.py) -> [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/hardening.py) -> [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/credential_vault.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_registry.py) -> [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_cli_bridge.py) -> [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/killchain.py) -> [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/world_model.py) -> [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/cli_auth.py) -> [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/engagement_hooks.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py)

## Open Questions

- Why do 4 file(s) lack file-level docs (e.g. [`discord_c2.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/discord_c2.py))? What purpose do they serve?
- Can the cycle [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/payload_schema.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_loop.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/__init__.py) -> [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop/worker_agentic.py) -> [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_agent.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/loop_ai_bridge.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/orchestrator_config.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/hub.py) -> [`modules/mediation/engine_mediator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/mediation/engine_mediator.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/autonomous_exploit_engine.py) -> [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/modules/db.py) be broken with an interface?
- What would break if the most connected file in modules: lazyown changed?
- Should modules: lazyown be split, given cohesion 0.41?

## Sources

- [`cli/aliases.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/aliases.py)
- [`cli/auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/auto_crypto.py)
- [`cli/cli_enhancements.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/cli_enhancements.py)
- [`cli/commands/audit.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/audit.py)
- [`cli/commands/diagnostics.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/diagnostics.py)
- [`cli/commands/lazyloop.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/lazyloop.py)
- [`cli/commands/params_ops.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/params_ops.py)
- [`cli/commands/persist_migrated.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/persist_migrated.py)
- [`cli/commands/purple_team.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/purple_team.py)
- [`cli/commands/recon_migrated.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/recon_migrated.py)
- [`cli/commands/redteam_gym.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/redteam_gym.py)
- [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/commands/security.py)
- [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/engagement_hooks.py)
- [`cli/lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/lazy_orchestrator.py)
- [`cli/orchestrator_assets_tabs.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/orchestrator_assets_tabs.py)
- [`cli/plugin_tiers.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/plugin_tiers.py)
- [`cli/purple_tui.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/purple_tui.py)
- [`cli/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/scope_guard.py)
- [`cli/tui_forms.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/cli/tui_forms.py)
- [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/77ea5bf94ff881ac827386d4fc51727831bf4f6d/core/__init__.py)
- *... and 131 more*
