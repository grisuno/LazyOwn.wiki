# modules/selection

*Community 10 | 34 files | cohesion 0.55*

## Definition

This community groups 34 file(s) rooted at `modules/selection` with dominant language py (cohesion 0.55). Central symbols: `ActionDecision`, `AddonInfo`, `AddonRegistry`, `AddonUpdateResult`, `AdversarySelector`, `AtomicSelector`, `BloodhoundSelector`, `BridgeSelector`. Core file: [`cli/marketplace_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py) (66 symbols). Documented purpose: Plugin/addon marketplace commands.  Discover, install, and manage community plugins, lazyaddons, and Lua payload generators from local and remote sources..

## Files

### `modules/selection` (20 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/__init__.py) | py | utility | 0 | yes |
| [`modules/selection/_phase_categories.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/_phase_categories.py) | py | utility | 1 | yes |
| [`modules/selection/adversary.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/adversary.py) | py | utility | 6 | yes |
| [`modules/selection/atomic.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/atomic.py) | py | utility | 2 | yes |
| [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/base.py) | py | utility | 4 | yes |
| [`modules/selection/bloodhound.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/bloodhound.py) | py | utility | 2 | yes |

### `modules` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/addon_updater.py) | py | utility | 10 | yes |
| [`modules/campaign_blacklist.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/campaign_blacklist.py) | py | utility | 4 | yes |
| [`modules/chain_match.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/chain_match.py) | py | utility | 7 | yes |
| [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/daemon_selectors.py) | py | utility | 24 | no |
| [`modules/metrics.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/metrics.py) | py | utility | 24 | yes |
| [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/module_registry.py) | py | utility | 30 | yes |

### `cli` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/marketplace_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py) | py | infrastructure | 66 | yes |
| [`cli/plugin_tiers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/plugin_tiers.py) | py | infrastructure | 8 | yes |

### `skills/mcp_tools` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/list_modules.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/list_modules.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/metrics_summary.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/metrics_summary.py) | py | utility | 1 | yes |

### `tests` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_addon_updater.py) | py | testing | 13 | yes |
| [`tests/test_module_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_module_registry.py) | py | testing | 29 | yes |

### `cli/commands` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/marketplace.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py) | py | utility | 19 | yes |

### `static/js` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`static/js/select2-4.1.0.min.js`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/static/js/select2-4.1.0.min.js) | js | utility | 3 | yes |

*... and 14 more files in this community.*


## Key Symbols

- `_safe_git_clone` (function, [`cli/commands/marketplace.py:47`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L47)) `def _safe_git_clone(repo_url, dest, depth)` - Clone a git repository shallow, returning success.
- `MarketplaceCommandSet` (class, [`cli/commands/marketplace.py:62`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L62)) `class MarketplaceCommandSet(LazyOwnCommandSet)` - Browse and install community plugins, addons, and tool integrations.
- `_registry` (method, [`cli/commands/marketplace.py:68`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L68)) `def _registry(self)`
- `_tiers` (method, [`cli/commands/marketplace.py:74`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L74)) `def _tiers(self)` - Load explicit tier overrides from plugins/tiers.yaml.
- `_ratings_path` (method, [`cli/commands/marketplace.py:78`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L78)) `def _ratings_path(self)` - Return the operator-local ratings store.
- `_tier_label` (method, [`cli/commands/marketplace.py:82`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L82)) `def _tier_label(self, name, tiers)` - Resolve the display tier for an installed name.
- `_installed_plugins` (method, [`cli/commands/marketplace.py:86`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L86)) `def _installed_plugins(self)` - Return dict of category -> list of installed names.
- `do_marketplace` (method, [`cli/commands/marketplace.py:104`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L104)) `def do_marketplace(self, line)` - Discover and install community plugins, addons, and tools.
- `_mp_list` (method, [`cli/commands/marketplace.py:178`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L178)) `def _mp_list(self, tier_filter)` - Display installed plugins grouped by category, optionally tier-filtered.
- `_mp_search` (method, [`cli/commands/marketplace.py:206`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L206)) `def _mp_search(self, query)` - Search installed and suggest community plugins.
- `_mp_install` (method, [`cli/commands/marketplace.py:244`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L244)) `def _mp_install(self, name)` - Install a plugin from the community repository.
- `_mp_update` (method, [`cli/commands/marketplace.py:303`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L303)) `def _mp_update(self)` - Refresh the community plugin index.
- `_mp_update_addons` (method, [`cli/commands/marketplace.py:336`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L336)) `def _mp_update_addons(self, args)` - Git update opted-in lazyaddons through the shared updater.
- `_mp_info` (method, [`cli/commands/marketplace.py:354`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L354)) `def _mp_info(self, name)` - Show detailed information about a plugin.
- `_mp_rate` (method, [`cli/commands/marketplace.py:401`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L401)) `def _mp_rate(self, name, raw_stars)` - Record an operator rating for a plugin.
- `_mp_ratings` (method, [`cli/commands/marketplace.py:415`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L415)) `def _mp_ratings(self, name)` - Show recorded operator ratings, optionally for one plugin.
- `_mp_interactive_config` (method, [`cli/commands/marketplace.py:435`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L435)) `def _mp_interactive_config(self)` - Launch the interactive marketplace configurator (curses TUI).
- `do_marketplace_config` (method, [`cli/commands/marketplace.py:447`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L447)) `def do_marketplace_config(self, line)` - Interactive marketplace manager (Textual TUI).
- `_mp_toggle_addon` (method, [`cli/commands/marketplace.py:490`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py#L490)) `def _mp_toggle_addon(self, name, enable_state)` - Enable or disable an addon by name across all directories.
- `MarketplaceConfig` (class, [`cli/marketplace_config.py:78`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py#L78)) `class MarketplaceConfig` - Centralised labels, columns and file templates.
- `AddonInfo` (class, [`cli/marketplace_config.py:134`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py#L134)) `class AddonInfo` - One marketplace entry plus the rules to read and persist it.
- `from_path` (method, [`cli/marketplace_config.py:151`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py#L151)) `def from_path(cls, path, kind)` - Build one entry from its file, tolerating malformed content.
- `_from_yaml` (method, [`cli/marketplace_config.py:160`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py#L160)) `def _from_yaml(cls, path, kind)` - Parse a YAML addon or plugin metadata file.
- `_from_json` (method, [`cli/marketplace_config.py:184`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py#L184)) `def _from_json(cls, path, kind)` - Parse a ``.tool`` JSON job.
- `_from_read_only` (method, [`cli/marketplace_config.py:206`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py#L206)) `def _from_read_only(cls, path, kind)` - Build a read-only YARA or Nuclei row.
- `toggleable` (method, [`cli/marketplace_config.py:221`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py#L221)) `def toggleable(self)` - Return whether this entry has a persisted enable/disable flag.
- `read_text` (method, [`cli/marketplace_config.py:225`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py#L225)) `def read_text(self)` - Return the raw file text, capped for the in-app editor.
- `read_data` (method, [`cli/marketplace_config.py:229`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py#L229)) `def read_data(self)` - Return the parsed mapping for the entry's format.
- `validate_text` (method, [`cli/marketplace_config.py:238`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py#L238)) `def validate_text(self, text)` - Raise ``ValueError`` when the edited document is not usable.
- `save_text` (method, [`cli/marketplace_config.py:260`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py#L260)) `def save_text(self, text)` - Validate and atomically rewrite the raw entry.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 47
- Cross-boundary resolved imports (EXTRACTED): 45

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- [cycle] [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py) -> [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/daemon_selectors.py) -> [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/swan_agent.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py)
- [cycle] [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py) -> [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/daemon_selectors.py) -> [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/swan_agent.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py)
- [cycle] [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_parquet_db.py) -> [`modules/selection/parquet.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/parquet.py) -> [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_parquet_db.py)

## Open Questions

- Why do 3 file(s) lack file-level docs (e.g. [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/daemon_selectors.py))? What purpose do they serve?
- Can the cycle [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py) -> [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/daemon_selectors.py) -> [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/swan_agent.py) be broken with an interface?
- What would break if the most connected file in modules/selection changed?
- Should modules/selection be split, given cohesion 0.55?

## Sources

- [`cli/commands/marketplace.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/marketplace.py)
- [`cli/marketplace_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/marketplace_config.py)
- [`cli/plugin_tiers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/plugin_tiers.py)
- [`modules/addon_updater.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/addon_updater.py)
- [`modules/campaign_blacklist.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/campaign_blacklist.py)
- [`modules/chain_match.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/chain_match.py)
- [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/daemon_selectors.py)
- [`modules/metrics.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/metrics.py)
- [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/module_registry.py)
- [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/__init__.py)
- [`modules/selection/_phase_categories.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/_phase_categories.py)
- [`modules/selection/adversary.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/adversary.py)
- [`modules/selection/atomic.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/atomic.py)
- [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/base.py)
- [`modules/selection/bloodhound.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/bloodhound.py)
- [`modules/selection/bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/bridge.py)
- [`modules/selection/chain.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/chain.py)
- [`modules/selection/command_selector.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/command_selector.py)
- [`modules/selection/cred_spray.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/cred_spray.py)
- [`modules/selection/edb.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/edb.py)
- *... and 14 more*
