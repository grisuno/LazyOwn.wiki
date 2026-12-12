# skills/mcp_tools: addon_creator

*Community 12 | 33 files | cohesion 0.41*

## Definition

This community groups 33 file(s) rooted at `skills/mcp_tools` with dominant language py (cohesion 0.41). Central symbols: `AddonCreatorConfig`, `AddonDraft`, `AddonStore`, `AddonValidationError`, `AddonValidator`, `AddonYamlRenderer`, `AutoNucleiEngine`, `AutoNucleiResult`. Core file: [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_addon_creator.py) (86 symbols). Documented purpose: Exploit advisor: connects nmap scan results to exploit search and next-step commands.  Two responsibilities: 1. Parse nmap XML files and extract structured (por.

## Files

### `skills/mcp_tools` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/create_param.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/create_param.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/delete_param.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/delete_param.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/get_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/get_config.py) | py | infrastructure | 1 | yes |

### `tests` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_addon_creator.py) | py | testing | 86 | yes |
| [`tests/test_addon_migration_parity.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_addon_migration_parity.py) | py | testing | 10 | yes |

### `modules` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/auto_nuclei.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/auto_nuclei.py) | py | utility | 23 | yes |
| [`modules/lazymode_playbook.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazymode_playbook.py) | py | utility | 6 | yes |

### `core` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/addon_args.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/addon_args.py) | py | utility | 7 | yes |
| [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py) | py | utility | 17 | yes |

### `sdk` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`sdk/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/sdk/__init__.py) | py | utility | 0 | yes |
| [`sdk/errors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/sdk/errors.py) | py | utility | 4 | yes |

### `sdk/lazymode` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/sdk/lazymode/__init__.py) | py | utility | 0 | yes |
| [`sdk/lazymode/_bootstrap.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/sdk/lazymode/_bootstrap.py) | py | infrastructure | 4 | yes |

### `poc_tui` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`poc_tui/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/config.py) | py | infrastructure | 11 | yes |
| [`poc_tui/plugin_loader.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/plugin_loader.py) | py | infrastructure | 21 | yes |

### `cli` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/exploit_advisor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/exploit_advisor.py) | py | utility | 5 | yes |

### `lazyc2` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/addon_creator.py) | py | utility | 39 | yes |

### `lazyc2/blueprints` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/addons.py) | py | presentation | 14 | yes |

### `modules/loop` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_lazymode.py) | py | utility | 19 | yes |

### `modules/sinks` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/sinks/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/__init__.py) | py | utility | 0 | yes |

*... and 13 more files in this community.*


## Key Symbols

- `ExploitHit` (class, [`cli/exploit_advisor.py:35`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/exploit_advisor.py#L35)) `class ExploitHit` - One exploit result from any source.
- `ServiceResult` (class, [`cli/exploit_advisor.py:44`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/exploit_advisor.py#L44)) `class ServiceResult` - Aggregated results for one service after exploit search.
- `print_exploit_summary` (function, [`cli/exploit_advisor.py:58`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/exploit_advisor.py#L58)) `def print_exploit_summary(results, rhost)` - Print a rich summary table of exploit search results with next-step commands.
- `save_ss_results` (function, [`cli/exploit_advisor.py:132`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/exploit_advisor.py#L132)) `def save_ss_results(results, rhost, sessions_dir)` - Save exploit search results to sessions/ss_results_<rhost>.json.
- `inject_exploit_tasks` (function, [`cli/exploit_advisor.py:174`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/exploit_advisor.py#L174)) `def inject_exploit_tasks(results, rhost, tasks_path)` - Append one task per service with significant exploit hits to tasks.json.
- `is_arg_name` (function, [`core/addon_args.py:41`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/addon_args.py#L41)) `def is_arg_name(name)` - Return whether *name* belongs to the runtime ``argN`` namespace.
- `extract_cli_args` (function, [`core/addon_args.py:56`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/addon_args.py#L56)) `def extract_cli_args(tokens)` - Split ``--name value`` / ``--name=value`` pairs out of *tokens*.
- `render_command` (function, [`core/addon_args.py:98`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/addon_args.py#L98)) `def render_command(template, ctx, cli_args, defaults, quote_classic)` - Render one addon command template.
- `_resolve` (function, [`core/addon_args.py:137`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/addon_args.py#L137)) `def _resolve(name)`
- `_sub_double` (function, [`core/addon_args.py:143`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/addon_args.py#L143)) `def _sub_double(match)`
- `_sub_single` (function, [`core/addon_args.py:148`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/addon_args.py#L148)) `def _sub_single(match)`
- `_drop_unresolved` (function, [`core/addon_args.py:159`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/addon_args.py#L159)) `def _drop_unresolved(tokens)` - Mark which tokens survive the unresolved-``{argN}`` token-drop.
- `OperatorParam` (class, [`core/param_registry.py:116`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L116)) `class OperatorParam` - One operator-declared parameter.
- `as_entry` (method, [`core/param_registry.py:135`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L135)) `def as_entry(self)` - Return the YAML mapping stored in `[`params/operator.yaml`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/params/operator.yaml)`.
- `to_spec` (method, [`core/param_registry.py:144`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L144)) `def to_spec(self)` - Return the payload schema spec for this parameter.
- `registry_path` (function, [`core/param_registry.py:160`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L160)) `def registry_path(root)` - Return the operator registry file path.
- `normalise_kind` (function, [`core/param_registry.py:174`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L174)) `def normalise_kind(kind)` - Return the canonical kind name for a user-supplied kind.
- `effective_value` (function, [`core/param_registry.py:189`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L189)) `def effective_value(entry)` - Return the value a parameter contributes to the shell params.
- `_entry_to_param` (function, [`core/param_registry.py:206`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L206)) `def _entry_to_param(name, entry)` - Build an :class:`OperatorParam` from one raw YAML entry.
- `load_entries` (function, [`core/param_registry.py:228`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L228)) `def load_entries(root)` - Return every operator-declared parameter.
- `list_params` (function, [`core/param_registry.py:258`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L258)) `def list_params(root, include_builtin, keyword)` - Return the parameters visible to the operator.
- `create_param` (function, [`core/param_registry.py:293`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L293)) `def create_param(name, kind, default, description, category, root)` - Create an operator parameter and persist it in the registry.
- `update_param` (function, [`core/param_registry.py:343`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L343)) `def update_param(name, default, description, kind, category, root)` - Update an operator parameter in place.
- `delete_param` (function, [`core/param_registry.py:389`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L389)) `def delete_param(name, root)` - Delete an operator parameter from the registry.
- `param_value` (function, [`core/param_registry.py:413`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L413)) `def param_value(name, root)` - Return the effective value of an operator parameter.
- `operator_specs` (function, [`core/param_registry.py:427`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L427)) `def operator_specs(root)` - Return the payload schema specs of the operator parameters.
- `apply_to_schema` (function, [`core/param_registry.py:439`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L439)) `def apply_to_schema(root)` - Register the operator parameters in the payload schema.
- `sync_shell_params` (function, [`core/param_registry.py:461`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L461)) `def sync_shell_params(shell, root)` - Push the operator parameters into a live shell parameter dict.
- `_write` (function, [`core/param_registry.py:484`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py#L484)) `def _write(entries, root)` - Persist the parameter mapping atomically (tmp + rename).
- `FieldKind` (class, [`core/payload_schema.py:96`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/payload_schema.py#L96)) `class FieldKind(StrEnum)` - Categorical type of a payload field used by validators and the wizard.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 43
- Cross-boundary resolved imports (EXTRACTED): 81

## Connections

- [EXTRACTED] depends_on community 2 <-> 12 (strength 0.9): Extracted import edge crosses communities: cli/assign.py imports core/payload_schema.py.
- [EXTRACTED] depends_on community 3 <-> 12 (strength 0.9): Extracted import edge crosses communities: cli/command_registration.py imports core/addon_args.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/payload_schema.py) via `subprocess` (3 hops)
- [cycle] [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_core.py) -> [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_lazymode.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)
- [cycle] [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/payload_schema.py) -> [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/payload_schema.py)
- [cycle] [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/payload_schema.py) -> [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/payload_schema.py)
- [layer strict] [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_addon_creator.py) (testing) -> [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/addons.py) (presentation)

## Open Questions

- Can the cycle [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_core.py) -> [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_lazymode.py) be broken with an interface?
- What would break if the most connected file in skills/mcp_tools: addon_creator changed?
- Should skills/mcp_tools: addon_creator be split, given cohesion 0.41?

## Sources

- [`cli/exploit_advisor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/exploit_advisor.py)
- [`core/addon_args.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/addon_args.py)
- [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/param_registry.py)
- [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/payload_schema.py)
- [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/addon_creator.py)
- [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/addons.py)
- [`modules/auto_nuclei.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/auto_nuclei.py)
- [`modules/lazymode_playbook.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazymode_playbook.py)
- [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_lazymode.py)
- [`modules/nmap_fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/nmap_fingerprint.py)
- [`modules/playbook_admin.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/playbook_admin.py)
- [`modules/sinks/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/__init__.py)
- [`poc_tui/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/config.py)
- [`poc_tui/plugin_loader.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/plugin_loader.py)
- [`sdk/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/sdk/__init__.py)
- [`sdk/errors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/sdk/errors.py)
- [`sdk/facade.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/sdk/facade.py)
- [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/sdk/lazymode/__init__.py)
- [`sdk/lazymode/_bootstrap.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/sdk/lazymode/_bootstrap.py)
- [`sdk/lazymode/index.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/sdk/lazymode/index.py)
- *... and 13 more*
