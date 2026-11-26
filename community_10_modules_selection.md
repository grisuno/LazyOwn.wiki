# modules/selection

*Community 10 | 42 files | cohesion 0.61*

## Definition

This community groups 42 file(s) rooted at `modules/selection` with dominant language py (cohesion 0.61). Central symbols: `ActionDecision`, `AdversarySelector`, `AtomicSelector`, `BridgeSelector`, `ChainSelector`, `CredentialSpraySelector`, `EDBSelector`, `IntelSelector`. Core file: [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/module_registry.py) (30 symbols). Documented purpose: Campaign command blacklist loaded from ``sessions/campaign_lessons.jsonl``.  A lesson with ``outcome == "failed"`` blacklists its command head under the lesson'.

## Files

### `modules/selection` (17 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/__init__.py) | py | utility | 0 | yes |
| [`modules/selection/_phase_categories.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/_phase_categories.py) | py | utility | 1 | yes |
| [`modules/selection/adversary.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/adversary.py) | py | utility | 6 | yes |
| [`modules/selection/atomic.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/atomic.py) | py | utility | 2 | yes |
| [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/base.py) | py | utility | 4 | yes |
| [`modules/selection/bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/bridge.py) | py | utility | 2 | yes |

### `tests` (17 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_chain_match_determinism.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_chain_match_determinism.py) | py | testing | 13 | yes |
| [`tests/test_chain_selector.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_chain_selector.py) | py | testing | 14 | yes |
| [`tests/test_chain_synth.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_chain_synth.py) | py | testing | 13 | yes |
| [`tests/test_intel_selector.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_intel_selector.py) | py | testing | 16 | yes |
| [`tests/test_lazy_probes.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazy_probes.py) | py | testing | 16 | yes |
| [`tests/test_loop_fire_pending.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_loop_fire_pending.py) | py | testing | 14 | yes |

### `modules` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/campaign_blacklist.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/campaign_blacklist.py) | py | utility | 4 | yes |
| [`modules/chain_match.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_match.py) | py | utility | 7 | yes |
| [`modules/chain_synth.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_synth.py) | py | utility | 7 | yes |
| [`modules/lazy_autofire.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py) | py | utility | 13 | yes |
| [`modules/lazy_probes.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_probes.py) | py | utility | 12 | yes |
| [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/module_registry.py) | py | utility | 30 | yes |

### `skills/mcp_tools` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/list_modules.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/list_modules.py) | py | utility | 1 | yes |

### `static/js` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`static/js/select2-4.1.0.min.js`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/static/js/select2-4.1.0.min.js) | js | utility | 3 | yes |

*... and 22 more files in this community.*


## Key Symbols

- `_lessons_path` (function, [`modules/campaign_blacklist.py:22`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/campaign_blacklist.py#L22)) `def _lessons_path()` - Return the lessons file path, resolved at call time for test isolation.
- `_load` (function, [`modules/campaign_blacklist.py:27`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/campaign_blacklist.py#L27)) `def _load()` - Parse the lessons file into a context -> blacklisted command-head map.
- `campaign_blacklist` (function, [`modules/campaign_blacklist.py:53`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/campaign_blacklist.py#L53)) `def campaign_blacklist()` - Return the cached blacklist, reloading when the lessons file changes.
- `blocked_commands` (function, [`modules/campaign_blacklist.py:63`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/campaign_blacklist.py#L63)) `def blocked_commands(category)` - Return command heads blacklisted for a category plus the global ``any``.
- `normalize_tags` (function, [`modules/chain_match.py:49`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_match.py#L49)) `def normalize_tags(tags)` - Return a chain's tags lowercased and aliased to the shared vocabulary.
- `service_tokens` (function, [`modules/chain_match.py:65`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_match.py#L65)) `def service_tokens(services)` - Normalise discovered service names into the chain tag vocabulary.
- `platform_ok` (function, [`modules/chain_match.py:75`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_match.py#L75)) `def platform_ok(platforms, os_hint)` - Return True when a chain's platforms admit the target OS hint.
- `score` (function, [`modules/chain_match.py:86`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_match.py#L86)) `def score(tags, phase, svc_tokens)` - Score one chain's tags for the phase and discovered services.
- `reset_cache` (function, [`modules/chain_match.py:101`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_match.py#L101)) `def reset_cache()` - Clear the process-wide registry scan cache (tests, long-lived loops).
- `load_rows` (function, [`modules/chain_match.py:109`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_match.py#L109)) `def load_rows(allow_lab, ttl)` - Return enabled, valid, non-lab chain rows, cached for the TTL.
- `best_chain` (function, [`modules/chain_match.py:139`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_match.py#L139)) `def best_chain(phase, os_hint, services, exclude, allow_lab, rows, ttl)` - Return the ``(name, reason)`` of the best matching chain, or None.
- `_slug` (function, [`modules/chain_synth.py:31`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_synth.py#L31)) `def _slug(name)`
- `_wordlist` (function, [`modules/chain_synth.py:35`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_synth.py#L35)) `def _wordlist(param, fallback)`
- `_service_steps` (function, [`modules/chain_synth.py:44`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_synth.py#L44)) `def _service_steps(host, services)` - Build service-aware steps from open service facts.
- `synth_chain_data` (function, [`modules/chain_synth.py:91`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_synth.py#L91)) `def synth_chain_data(playbook, target, services, has_creds, os_hint, include_c2,` - Compose the chain dict for a host; (data, notes).
- `facts_for_target` (function, [`modules/chain_synth.py:243`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_synth.py#L243)) `def facts_for_target(target)` - Pull host facts from the FactStore for synthesis inputs.
- `synth_technique_chain_data` (function, [`modules/chain_synth.py:272`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_synth.py#L272)) `def synth_technique_chain_data(target, techniques, os_hint)` - Compose a focused chain of ordered MITRE/atomic technique steps.
- `write_generated_chain` (function, [`modules/chain_synth.py:339`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_synth.py#L339)) `def write_generated_chain(data, chains_dir)` - Validate and persist the generated chain file; returns (path, errors).
- `autofire_armed` (function, [`modules/lazy_autofire.py:41`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py#L41)) `def autofire_armed(payload)` - Whether the operator armed autofire in `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/payload.json)`.
- `consider_report` (function, [`modules/lazy_autofire.py:53`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py#L53)) `def consider_report(report, chains_dir, state_path, armed, now)` - Turn fire-tier bounded matches into a confirmation chain.
- `fire_from_file` (function, [`modules/lazy_autofire.py:133`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py#L133)) `def fire_from_file(target, feed_path)` - Consider the saved exposure report of one target.
- `sweep_state` (function, [`modules/lazy_autofire.py:161`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py#L161)) `def sweep_state(state_path, now)` - Drop expired cooldown entries to keep the state file small.
- `status` (function, [`modules/lazy_autofire.py:181`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py#L181)) `def status(payload, state_path)` - Summarize autofire for the operator surfaces.
- `_fire_matches` (function, [`modules/lazy_autofire.py:200`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py#L200)) `def _fire_matches(report)` - Extract fire-tier, in-range matches with a port to probe.
- `_cooldown_filter` (function, [`modules/lazy_autofire.py:214`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py#L214)) `def _cooldown_filter(fires, state, target, moment, chains_dir)` - Split fire rows into usable ones and the cause of each skip.
- `_existing_chain_tokens` (function, [`modules/lazy_autofire.py:251`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py#L251)) `def _existing_chain_tokens(chains_dir, slug)` - CVE ids already covered by a chain file for this target.
- `_chain_data` (function, [`modules/lazy_autofire.py:261`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py#L261)) `def _chain_data(target, fires)` - Compose the read-only confirmation chain data bundle.
- `_load_state` (function, [`modules/lazy_autofire.py:324`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py#L324)) `def _load_state(path)` - Read the cooldown state atomically, defaulting to empty.
- `_save_state` (function, [`modules/lazy_autofire.py:334`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py#L334)) `def _save_state(path, state)` - Write the cooldown state atomically, best-effort.
- `_stamp_cooldown` (function, [`modules/lazy_autofire.py:348`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py#L348)) `def _stamp_cooldown(state, target, cves, moment)` - Record cooldown stamps for the freshly handled cves.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 83
- Cross-boundary resolved imports (EXTRACTED): 68

## Connections

- [EXTRACTED] depends_on community 6 <-> 10 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports modules/chain_synth.py.

## Risks

- [cycle] [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/lazyown_parquet_db.py) -> [`modules/selection/parquet.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/parquet.py) -> [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/lazyown_parquet_db.py)

## Open Questions

- Why do 1 file(s) lack file-level docs (e.g. [`modules/selection/edb.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/edb.py))? What purpose do they serve?
- Can the cycle [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/lazyown_parquet_db.py) -> [`modules/selection/parquet.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/parquet.py) be broken with an interface?
- What would break if the most connected file in modules/selection changed?
- Should modules/selection be split, given cohesion 0.61?

## Sources

- [`modules/campaign_blacklist.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/campaign_blacklist.py)
- [`modules/chain_match.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_match.py)
- [`modules/chain_synth.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/chain_synth.py)
- [`modules/lazy_autofire.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_autofire.py)
- [`modules/lazy_probes.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_probes.py)
- [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/module_registry.py)
- [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/__init__.py)
- [`modules/selection/_phase_categories.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/_phase_categories.py)
- [`modules/selection/adversary.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/adversary.py)
- [`modules/selection/atomic.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/atomic.py)
- [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/base.py)
- [`modules/selection/bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/bridge.py)
- [`modules/selection/chain.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/chain.py)
- [`modules/selection/cred_spray.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/cred_spray.py)
- [`modules/selection/edb.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/edb.py)
- [`modules/selection/intel.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/intel.py)
- [`modules/selection/lazyscript.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/lazyscript.py)
- [`modules/selection/module.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/module.py)
- [`modules/selection/parquet.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/parquet.py)
- [`modules/selection/playbook.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/selection/playbook.py)
- *... and 22 more*
