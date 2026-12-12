# skills/claude_md_orchestrator

*Community 9 | 39 files | cohesion 0.48*

## Definition

This community groups 39 file(s) rooted at `skills/claude_md_orchestrator` with dominant language py (cohesion 0.48). Central symbols: `BddResult`, `CalderaCommandSet`, `CancelCause`, `CheckResult`, `CicdResult`, `CicleState`, `CicleStateFile`, `ClaudeMdLoader`. Core file: [`tests/test_phase1_data_gaps.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_phase1_data_gaps.py) (58 symbols). Documented purpose: Caldera-style command set — operation lifecycle, TTP coverage, and planner.  Wires the new ``modules/operation``, ``modules/planner``, and ``modules/ttp_coverag.

## Files

### `skills/claude_md_orchestrator` (12 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/claude_md_orchestrator/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/claude_md_orchestrator/__init__.py) | py | utility | 0 | yes |
| [`skills/claude_md_orchestrator/bdd_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/claude_md_orchestrator/bdd_agent.py) | py | utility | 8 | yes |
| [`skills/claude_md_orchestrator/boy_scout.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/claude_md_orchestrator/boy_scout.py) | py | utility | 5 | yes |

### `modules` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/llm_client.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_client.py) | py | infrastructure | 12 | yes |
| [`modules/obs_parser.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/obs_parser.py) | py | utility | 42 | yes |
| [`modules/operation.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/operation.py) | py | utility | 23 | yes |

### `tests` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_command_allowlist.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_command_allowlist.py) | py | testing | 14 | yes |
| [`tests/test_command_allowlist_behavior.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_command_allowlist_behavior.py) | py | testing | 3 | yes |

### `skills` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/lazyown_claudemd.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_claudemd.py) | py | utility | 8 | yes |
| [`skills/lazyown_hooks.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_hooks.py) | py | utility | 14 | yes |

### `cli/commands` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py) | py | utility | 21 | yes |
| [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py) | py | utility | 11 | yes |

### `modules/loop` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/planner_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_bridge.py) | py | utility | 4 | yes |
| [`modules/loop/terminal_reason.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/terminal_reason.py) | py | utility | 6 | yes |

### `skills/mcp_tools` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/playbook_generate.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/playbook_generate.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/playbook_run.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/playbook_run.py) | py | utility | 3 | yes |

### `contrib/legacy` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazyaddon_creator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyaddon_creator.py) | py | utility | 14 | yes |

### `lazyc2/security` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/security/command_allowlist.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/command_allowlist.py) | py | utility | 8 | yes |

### `modules/sinks` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/sinks/world_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/world_model.py) | py | business_logic | 1 | yes |

### `skills/tests` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/tests/test_harness_e2e.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/tests/test_harness_e2e.py) | py | testing | 10 | yes |

*... and 19 more files in this community.*


## Key Symbols

- `_resolve_manager` (function, [`cli/commands/caldera.py:49`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L49)) `def _resolve_manager()`
- `_resolve_coverage` (function, [`cli/commands/caldera.py:53`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L53)) `def _resolve_coverage()`
- `_resolve_planner` (function, [`cli/commands/caldera.py:59`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L59)) `def _resolve_planner(shell)`
- `CalderaCommandSet` (class, [`cli/commands/caldera.py:66`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L66)) `class CalderaCommandSet(LazyOwnCommandSet)` - Operation lifecycle, TTP coverage, and fact-based planner.
- `_shell` (method, [`cli/commands/caldera.py:72`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L72)) `def _shell(self)`
- `do_op_list` (method, [`cli/commands/caldera.py:80`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L80)) `def do_op_list(self, line)` - List all operations.
- `do_op_create` (method, [`cli/commands/caldera.py:96`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L96)) `def do_op_create(self, line)` - Create a new planned operation.
- `do_op_plan` (method, [`cli/commands/caldera.py:114`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L114)) `def do_op_plan(self, line)` - Populate operation steps from a playbook YAML or via MITRE derive.
- `do_op_start` (method, [`cli/commands/caldera.py:141`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L141)) `def do_op_start(self, line)` - Start (or resume) an operation.
- `do_op_pause` (method, [`cli/commands/caldera.py:166`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L166)) `def do_op_pause(self, line)` - Pause a running operation.
- `do_op_resume` (method, [`cli/commands/caldera.py:183`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L183)) `def do_op_resume(self, line)` - Resume a paused operation.
- `do_op_stop` (method, [`cli/commands/caldera.py:200`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L200)) `def do_op_stop(self, line)` - Stop a running operation.
- `do_op_status` (method, [`cli/commands/caldera.py:217`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L217)) `def do_op_status(self, line)` - Show the status of an operation.
- `do_op_timeline` (method, [`cli/commands/caldera.py:249`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L249)) `def do_op_timeline(self, line)` - Show the event timeline of an operation.
- `do_op_report` (method, [`cli/commands/caldera.py:272`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L272)) `def do_op_report(self, line)` - Generate a full report for an operation.
- `do_ttp_matrix` (method, [`cli/commands/caldera.py:290`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L290)) `def do_ttp_matrix(self, line)` - Render the MITRE ATT&CK coverage matrix across all operations.
- `do_ttp_rebuild` (method, [`cli/commands/caldera.py:299`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L299)) `def do_ttp_rebuild(self, line)` - Re-walk the operations directory to refresh the coverage matrix.
- `do_ttp_show` (method, [`cli/commands/caldera.py:309`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L309)) `def do_ttp_show(self, line)` - Show details for a single MITRE technique.
- `do_plan` (method, [`cli/commands/caldera.py:336`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L336)) `def do_plan(self, line)` - Pick the next best technique to run for a target.
- `do_plan_detail` (method, [`cli/commands/caldera.py:364`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L364)) `def do_plan_detail(self, line)` - Show the full ranked plan (all candidates) for a target.
- `do_plan_apply` (method, [`cli/commands/caldera.py:391`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py#L391)) `def do_plan_apply(self, line)` - Run the planner, then auto-create and start an operation.
- `EnumCommandSet` (class, [`cli/commands/enum.py:31`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py#L31)) `class EnumCommandSet(LazyOwnCommandSet)` - Enumeration phase commands.
- `do_smbclient` (method, [`cli/commands/enum.py:38`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py#L38)) `def do_smbclient(self, line)` - Interacts with SMB shares using the `smbclient` command to perform the following operations:
- `do_smbclient_impacket` (method, [`cli/commands/enum.py:108`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py#L108)) `def do_smbclient_impacket(self, line)` - Interacts with SMB shares using the `smbclient` command to perform the following operations:
- `do_smbclient_py` (method, [`cli/commands/enum.py:178`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py#L178)) `def do_smbclient_py(self, line)` - Interacts with SMB shares using the `smbclient.py` command to perform the following operations:
- `do_smbmap` (method, [`cli/commands/enum.py:225`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py#L225)) `def do_smbmap(self, line)` - smbmap -H 10.10.10.3 [OPTIONS]
- `do_getnpusers` (method, [`cli/commands/enum.py:345`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py#L345)) `def do_getnpusers(self, line)` - sudo impacket-GetNPUsers mist.htb/ -no-pass -usersfile sessions/users.txt
- `do_psexec` (method, [`cli/commands/enum.py:390`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py#L390)) `def do_psexec(self, line)` - Executes the Impacket PSExec tool to attempt remote execution on the specified target.
- `do_psexec_py` (method, [`cli/commands/enum.py:446`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py#L446)) `def do_psexec_py(self, line)` - Executes the Impacket PSExec tool to attempt remote execution on the specified target.
- `do_rpcdump` (method, [`cli/commands/enum.py:502`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py#L502)) `def do_rpcdump(self, line)` - Executes the `rpcdump.py` script to dump RPC services from a target host.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 70
- Cross-boundary resolved imports (EXTRACTED): 86

## Connections

- [EXTRACTED] depends_on community 9 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/commands/caldera.py imports cli/commands/_base.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py) via `subprocess` (3 hops)
- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py) -> [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/secrets.py) -> [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/errors.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/_base.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py)
- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py) -> [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/secrets.py) -> [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/errors.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py)

## Open Questions

- Can the cycle [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py) -> [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/secrets.py) -> [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/errors.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/_base.py) be broken with an interface?
- What would break if the most connected file in skills/claude_md_orchestrator changed?
- Should skills/claude_md_orchestrator be split, given cohesion 0.48?

## Sources

- [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/caldera.py)
- [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py)
- [`contrib/legacy/lazyaddon_creator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyaddon_creator.py)
- [`lazyc2/security/command_allowlist.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/command_allowlist.py)
- [`modules/llm_client.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_client.py)
- [`modules/loop/planner_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_bridge.py)
- [`modules/loop/terminal_reason.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/terminal_reason.py)
- [`modules/obs_parser.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/obs_parser.py)
- [`modules/operation.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/operation.py)
- [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/planner.py)
- [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/playbook_engine.py)
- [`modules/sinks/world_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/world_model.py)
- [`modules/sleep_obfuscation.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sleep_obfuscation.py)
- [`modules/socks_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/socks_proxy.py)
- [`modules/ttp_coverage.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ttp_coverage.py)
- [`skills/claude_md_orchestrator/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/claude_md_orchestrator/__init__.py)
- [`skills/claude_md_orchestrator/bdd_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/claude_md_orchestrator/bdd_agent.py)
- [`skills/claude_md_orchestrator/boy_scout.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/claude_md_orchestrator/boy_scout.py)
- [`skills/claude_md_orchestrator/cicd_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/claude_md_orchestrator/cicd_agent.py)
- [`skills/claude_md_orchestrator/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/claude_md_orchestrator/config.py)
- *... and 19 more*
