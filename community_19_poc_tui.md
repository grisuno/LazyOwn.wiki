# poc_tui

*Community 19 | 2 files | cohesion 1.00*

## Definition

This community groups 2 file(s) rooted at `poc_tui` with dominant language py (cohesion 1.00). Central symbols: `PayloadConfig`, `PluginLoader`, `PluginSpec`, `_LuaAppProxy`, `__contains__`, `__getitem__`, `__init__`, `__post_init__`. Core file: [`poc_tui/plugin_loader.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py) (22 symbols). Documented purpose: Payload.json configuration manager for the TUI shell..

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`poc_tui/config.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py) | py | infrastructure | 11 | yes |
| [`poc_tui/plugin_loader.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py) | py | infrastructure | 22 | yes |

## Key Symbols

- `PayloadConfig` (class, [`poc_tui/config.py:12`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py#L12)) `class PayloadConfig` - Read/write access to payload.json settings.
- `__post_init__` (method, [`poc_tui/config.py:18`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py#L18)) `def __post_init__(self)`
- `reload` (method, [`poc_tui/config.py:21`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py#L21)) `def reload(self)` - Re-read payload.json from disk.
- `save` (method, [`poc_tui/config.py:28`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py#L28)) `def save(self)` - Persist current state back to payload.json.
- `get` (method, [`poc_tui/config.py:35`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py#L35)) `def get(self, key, default)`
- `set` (method, [`poc_tui/config.py:38`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py#L38)) `def set(self, key, value)`
- `keys` (method, [`poc_tui/config.py:41`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py#L41)) `def keys(self)`
- `items` (method, [`poc_tui/config.py:44`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py#L44)) `def items(self)`
- `__getitem__` (method, [`poc_tui/config.py:47`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py#L47)) `def __getitem__(self, key)`
- `__setitem__` (method, [`poc_tui/config.py:50`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py#L50)) `def __setitem__(self, key, value)`
- `__contains__` (method, [`poc_tui/config.py:53`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py#L53)) `def __contains__(self, key)`
- `PluginSpec` (class, [`poc_tui/plugin_loader.py:29`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L29)) `class PluginSpec` - Metadata for a single registered command.
- `_replace_placeholders` (function, [`poc_tui/plugin_loader.py:41`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L41)) `def _replace_placeholders(command, params)` - Replace {key} tokens with shell-safe values from params.
- `_subst` (function, [`poc_tui/plugin_loader.py:52`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L52)) `def _subst(match)`
- `_validate_clone_url` (function, [`poc_tui/plugin_loader.py:62`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L62)) `def _validate_clone_url(url)` - Validate a git clone URL, rejecting shell metacharacters.
- `PluginLoader` (class, [`poc_tui/plugin_loader.py:84`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L84)) `class PluginLoader` - Load and register all plugin types into a command registry.
- `__init__` (method, [`poc_tui/plugin_loader.py:91`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L91)) `def __init__(self, config, base_dir)`
- `_setup_lua` (method, [`poc_tui/plugin_loader.py:105`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L105)) `def _setup_lua(self)`
- `_lua_register` (method, [`poc_tui/plugin_loader.py:114`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L114)) `def _lua_register(self, name, func)` - Bridge: Lua calls register_command(name, fn) -> we wrap it.
- `wrapper` (function, [`poc_tui/plugin_loader.py:117`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L117)) `def wrapper(arg)`
- `_list_files` (method, [`poc_tui/plugin_loader.py:131`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L131)) `def _list_files(self, directory)`
- `load_all` (method, [`poc_tui/plugin_loader.py:139`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L139)) `def load_all(self)` - Load yaml addons, lua plugins, and .tool files. Return specs.
- `_load_yaml_addons` (method, [`poc_tui/plugin_loader.py:148`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L148)) `def _load_yaml_addons(self)`
- `_register_yaml_addon` (method, [`poc_tui/plugin_loader.py:161`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L161)) `def _register_yaml_addon(self, data)`
- `wrapper` (function, [`poc_tui/plugin_loader.py:172`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L172)) `def wrapper(arg)`
- `_load_lua_plugins` (method, [`poc_tui/plugin_loader.py:223`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L223)) `def _load_lua_plugins(self)`
- `_load_tool_files` (method, [`poc_tui/plugin_loader.py:248`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L248)) `def _load_tool_files(self)`
- `_register_tool` (method, [`poc_tui/plugin_loader.py:261`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L261)) `def _register_tool(self, data)`
- `wrapper` (function, [`poc_tui/plugin_loader.py:269`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L269)) `def wrapper(arg)`
- `_LuaAppProxy` (class, [`poc_tui/plugin_loader.py:291`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py#L291)) `class _LuaAppProxy` - Minimal proxy exposed to Lua plugins as the global ``app`` object.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 1
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in poc_tui changed?
- Should poc_tui be split, given cohesion 1.00?

## Sources

- [`poc_tui/config.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/config.py)
- [`poc_tui/plugin_loader.py`](https://github.com/grisuno/LazyOwn/blob/43ddc4b8a289c0e7e2d2d7c4f473a9f16bd46a34/poc_tui/plugin_loader.py)
