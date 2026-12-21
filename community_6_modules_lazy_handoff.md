# modules: lazy_handoff

*Community 6 | 116 files | cohesion 0.39*

## Definition

This community groups 116 file(s) rooted at `tests` with dominant language py (cohesion 0.39). Central symbols: `AESdecrypt`, `AESencrypt`, `BeaconConfig`, `BeaconConfigBuilder`, `BeaconHistoryConfig`, `BeaconLoopConfig`, `BeaconLoopReport`, `BeaconMutationCommandSet`. Core file: [`tests/test_lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_handoff.py) (114 symbols). Documented purpose: Mutation-engine CommandSet for Windows beacon recipes..

## Files

### `tests` (45 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_aes_key_propagation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_aes_key_propagation.py) | py | testing | 12 | yes |
| [`tests/test_beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_config_builder.py) | py | testing | 20 | yes |
| [`tests/test_beacon_first_checkin.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_first_checkin.py) | py | testing | 8 | yes |

### `modules` (37 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/ad_training_lab.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ad_training_lab.py) | py | utility | 24 | yes |
| [`modules/beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_config_builder.py) | py | infrastructure | 17 | yes |

### `core` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/c2_keyring.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/c2_keyring.py) | py | utility | 17 | yes |
| [`core/cli_session.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cli_session.py) | py | utility | 4 | yes |

### `cli/commands` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/beacon_mutation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py) | py | utility | 12 | yes |
| [`cli/commands/bof_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py) | py | utility | 20 | yes |

### `modules/beacon_mutation` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/beacon_mutation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/__init__.py) | py | utility | 0 | yes |
| [`modules/beacon_mutation/detection.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/detection.py) | py | utility | 5 | yes |

### `cli` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/orchestrator_assets_chains.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/orchestrator_assets_chains.py) | py | utility | 29 | yes |
| [`cli/scope_shell.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/scope_shell.py) | py | utility | 9 | yes |

### `lazyc2/beacons` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/beacons/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/beacons/__init__.py) | py | utility | 0 | yes |
| [`lazyc2/beacons/store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/beacons/store.py) | py | data_access | 21 | yes |

### `modules/loop` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/beacon_itinerary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/beacon_itinerary.py) | py | utility | 2 | yes |
| [`modules/loop/channel_secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/channel_secrets.py) | py | utility | 3 | yes |

### `skills/mcp_tools` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/auto_pwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/auto_pwn.py) | py | utility | 2 | yes |
| [`skills/mcp_tools/e2e_beacon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/e2e_beacon.py) | py | utility | 1 | yes |

### `lazyc2/security` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/security/cli_credentials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/security/cli_credentials.py) | py | utility | 4 | yes |

*... and 96 more files in this community.*


## Key Symbols

- `matrix_rows` (function, [`cli/commands/beacon_mutation.py:33`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py#L33)) `def matrix_rows(store, run_id)` - Collect normalized matrix rows from stored mutation reports.
- `BeaconMutationCommandSet` (class, [`cli/commands/beacon_mutation.py:38`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py#L38)) `class BeaconMutationCommandSet(LazyOwnCommandSet)` - Manage and run sandboxed beacon mutation recipes.
- `_llm_complete` (method, [`cli/commands/beacon_mutation.py:44`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py#L44)) `def _llm_complete(self, prompt, max_tokens)`
- `do_beacon_mutate` (method, [`cli/commands/beacon_mutation.py:66`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py#L66)) `def do_beacon_mutate(self, line)` - Run and manage sandboxed beacon mutation recipes.
- `_status` (method, [`cli/commands/beacon_mutation.py:136`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py#L136)) `def _status(self, store)`
- `_show` (method, [`cli/commands/beacon_mutation.py:149`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py#L149)) `def _show(self, store, recipe_id)`
- `_export` (method, [`cli/commands/beacon_mutation.py:156`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py#L156)) `def _export(self, store, recipe_id, destination)`
- `_matrix` (method, [`cli/commands/beacon_mutation.py:168`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py#L168)) `def _matrix(self, store, args)` - Print matrix rows, per-configuration summary or a Markdown table.
- `_matrix_caveats` (method, [`cli/commands/beacon_mutation.py:216`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py#L216)) `def _matrix_caveats()` - Return the fixed boundary caveats attached to matrix output.
- `_run` (method, [`cli/commands/beacon_mutation.py:225`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py#L225)) `def _run(self, rest)`
- `_recipe_platform` (method, [`cli/commands/beacon_mutation.py:276`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py#L276)) `def _recipe_platform(self, recipe_id, edr_name)` - Resolve target platform from the recipe, then the EDR profile.
- `_resolve_target` (method, [`cli/commands/beacon_mutation.py:304`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py#L304)) `def _resolve_target(self, selector, payload)` - Resolve the oracle target from an explicit selector or active gym.
- `BofMarketplaceCommandSet` (class, [`cli/commands/bof_registry.py:44`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L44)) `class BofMarketplaceCommandSet(LazyOwnCommandSet)` - BOF marketplace: search, install, stage, deploy and run BOFs on beacons.
- `_ensure_staging_dir` (method, [`cli/commands/bof_registry.py:51`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L51)) `def _ensure_staging_dir()` - Create and return the BOF staging directory path.
- `_stage_bof` (method, [`cli/commands/bof_registry.py:56`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L56)) `def _stage_bof(self, bof_name)` - Stage a compiled BOF via the delivery service.
- `do_bof_search` (method, [`cli/commands/bof_registry.py:87`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L87)) `def do_bof_search(self, line)` - Search the BOF catalog by keyword.
- `do_bof_info` (method, [`cli/commands/bof_registry.py:108`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L108)) `def do_bof_info(self, line)` - Show detailed information about a BOF.
- `do_bof_install` (method, [`cli/commands/bof_registry.py:143`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L143)) `def do_bof_install(self, line)` - Install and stage BOFs for beacon delivery.
- `do_bof_stage` (method, [`cli/commands/bof_registry.py:171`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L171)) `def do_bof_stage(self, line)` - Stage a BOF artifact through its lazyaddon beacon client.
- `do_bof_run` (method, [`cli/commands/bof_registry.py:191`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L191)) `def do_bof_run(self, line)` - Execute a BOF on a connected beacon.
- `do_bof_train` (method, [`cli/commands/bof_registry.py:248`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L248)) `def do_bof_train(self, line)` - Run a sequence of BOFs over one beacon, awaiting each result.
- `do_bof_deploy` (method, [`cli/commands/bof_registry.py:310`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L310)) `def do_bof_deploy(self, line)` - Deliver a staged beacon client onto a target and await check-in.
- `do_bof_beacons` (method, [`cli/commands/bof_registry.py:359`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L359)) `def do_bof_beacons(self, line)` - List beacons currently seen by the C2.
- `do_bof_results` (method, [`cli/commands/bof_registry.py:378`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L378)) `def do_bof_results(self, line)` - Show BOF execution history for one beacon.
- `do_bof_desktop` (method, [`cli/commands/bof_registry.py:410`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L410)) `def do_bof_desktop(self, line)` - Watch the desktop of a beacon host (MITRE T1113 / T1021.005).
- `do_bof_uninstall` (method, [`cli/commands/bof_registry.py:520`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L520)) `def do_bof_uninstall(self, line)` - Uninstall a BOF and remove its staged file.
- `do_bof_list` (method, [`cli/commands/bof_registry.py:542`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L542)) `def do_bof_list(self, line)` - List all installed and staged BOFs.
- `do_bof_catalog` (method, [`cli/commands/bof_registry.py:574`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L574)) `def do_bof_catalog(self, line)` - List all BOFs available in the curated catalog.
- `_ensure_stage_token` (method, [`cli/commands/bof_registry.py:609`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L609)) `def _ensure_stage_token(self)` - Return the payload staging token, generating one when absent.
- `_ensure_beacon_staged` (method, [`cli/commands/bof_registry.py:634`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py#L634)) `def _ensure_beacon_staged(self)` - Stage the blacksandbeacon client when the /s/ copy is missing.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 399
- Cross-boundary resolved imports (EXTRACTED): 569

## Connections

- [EXTRACTED] depends_on community 2 <-> 6 (strength 0.9): Extracted import edge crosses communities: cli/aliases.py imports core/config.py.
- [EXTRACTED] depends_on community 13 <-> 6 (strength 0.9): Extracted import edge crosses communities: cli/command_registration.py imports core/safe_exec.py.
- [EXTRACTED] depends_on community 14 <-> 6 (strength 0.9): Extracted import edge crosses communities: cli/commands/ai.py imports modules/llm_yaml_repair.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/banner_config.py) -> [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/banner_config.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/banner_config.py) -> [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py) via `subprocess` (3 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/banner_config.py) -> [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py) via `subprocess` (3 hops)
- [cycle] [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py) -> [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py) -> [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py) -> [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py) -> [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py) -> [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py)
- [cycle] [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py) -> [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py)
- [cycle] [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py) -> [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py) -> [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py)
- [cycle] [`modules/beacon_mutation/sandbox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/sandbox.py) -> [`modules/beacon_mutation/sandbox_linux.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/sandbox_linux.py) -> [`modules/beacon_mutation/sandbox.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_mutation/sandbox.py)
- [dataflow UNCHECKED_ALLOC] [`cli/commands/dns_exfil.py:221`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/dns_exfil.py#L221) `do_dns_exfil_listen` `sock`: Result of allocator stored in `sock` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`cli/commands/postexp.py:2717`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/postexp.py#L2717) `do_aes_pe` `file`: Result of allocator stored in `file` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`core/c2_keyring.py:125`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/c2_keyring.py#L125) `_vault_salt` `descriptor`: Result of allocator stored in `descriptor` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`core/c2_keyring.py:180`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/c2_keyring.py#L180) `_raw_vault_key` `descriptor`: Result of allocator stored in `descriptor` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`core/config.py:376`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L376) `_load_raw_payload` `fh`: Result of allocator stored in `fh` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`core/config.py:493`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L493) `_payload_write_lock` `lock_file`: Result of allocator stored in `lock_file` is never checked against NULL.

## Open Questions

- Why do 2 file(s) lack file-level docs (e.g. [`tests/test_reference_corpus_hygiene.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_reference_corpus_hygiene.py))? What purpose do they serve?
- Can the cycle [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py) -> [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py) -> [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py) be broken with an interface?
- What would break if the most connected file in modules: lazy_handoff changed?
- Should modules: lazy_handoff be split, given cohesion 0.39?

## Sources

- [`cli/commands/beacon_mutation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/beacon_mutation.py)
- [`cli/commands/bof_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/bof_registry.py)
- [`cli/commands/c2_profile.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/c2_profile.py)
- [`cli/commands/dns_exfil.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/dns_exfil.py)
- [`cli/commands/payload_generation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/payload_generation.py)
- [`cli/commands/postexp.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/postexp.py)
- [`cli/commands/sleep_obfuscation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/sleep_obfuscation.py)
- [`cli/commands/socks_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/socks_proxy.py)
- [`cli/orchestrator_assets_chains.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/orchestrator_assets_chains.py)
- [`cli/scope_shell.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/scope_shell.py)
- [`core/c2_keyring.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/c2_keyring.py)
- [`core/cli_session.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cli_session.py)
- [`core/command_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py)
- [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py)
- [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py)
- [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py)
- [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py)
- [`core/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py)
- [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/session_secrets.py)
- [`lazyc2/beacons/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/beacons/__init__.py)
- *... and 96 more*
