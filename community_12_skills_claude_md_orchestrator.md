# skills/claude_md_orchestrator

*Community 12 | 35 files | cohesion 0.52*

## Definition

This community groups 35 file(s) rooted at `skills/claude_md_orchestrator` with dominant language py (cohesion 0.52). Central symbols: `AdvisoryLedger`, `BddResult`, `BeaconConfig`, `BeaconConfigBuilder`, `CapacityEnvelope`, `CheckResult`, `CheckpointLedger`, `CicdResult`. Core file: [`tests/test_c2_profile_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_c2_profile_engine.py) (63 symbols). Documented purpose: Enumeration command set.  Service enumeration commands: SMB, RPC, LDAP quick checks, and related impacket tools..

## Files

### `skills/claude_md_orchestrator` (12 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/claude_md_orchestrator/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/__init__.py) | py | utility | 0 | yes |
| [`skills/claude_md_orchestrator/bdd_agent.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/bdd_agent.py) | py | utility | 8 | yes |
| [`skills/claude_md_orchestrator/boy_scout.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/boy_scout.py) | py | utility | 5 | yes |
| [`skills/claude_md_orchestrator/cicd_agent.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/cicd_agent.py) | py | utility | 7 | yes |

### `tests` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_beacon_config_builder.py) | py | testing | 20 | yes |
| [`tests/test_bof_delivery.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_bof_delivery.py) | py | testing | 35 | yes |
| [`tests/test_c2_profile_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_c2_profile_engine.py) | py | testing | 63 | yes |
| [`tests/test_command_allowlist.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/tests/test_command_allowlist.py) | py | testing | 14 | yes |

### `modules/guardrails` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/guardrails/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/guardrails/__init__.py) | py | utility | 0 | yes |
| [`modules/guardrails/advisories.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/guardrails/advisories.py) | py | utility | 15 | yes |
| [`modules/guardrails/budget.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/guardrails/budget.py) | py | utility | 16 | yes |

### `modules` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py) | py | infrastructure | 16 | yes |
| [`modules/c2_profile_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/c2_profile_engine.py) | py | utility | 47 | yes |
| [`modules/sleep_obfuscation.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/sleep_obfuscation.py) | py | utility | 28 | yes |

### `skills` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/lazyown_claudemd.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/lazyown_claudemd.py) | py | utility | 8 | yes |
| [`skills/lazyown_hooks.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/lazyown_hooks.py) | py | utility | 14 | yes |
| [`skills/lazyown_permissions.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/lazyown_permissions.py) | py | utility | 16 | yes |

### `cli/commands` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py) | py | utility | 11 | yes |

### `lazyc2/security` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/security/command_allowlist.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/security/command_allowlist.py) | py | utility | 8 | yes |

### `skills/tests` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/tests/test_harness_e2e.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/tests/test_harness_e2e.py) | py | testing | 10 | yes |

*... and 15 more files in this community.*


## Key Symbols

- `EnumCommandSet` (class, [`cli/commands/enum.py:31`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py#L31)) `class EnumCommandSet(LazyOwnCommandSet)` - Enumeration phase commands.
- `do_smbclient` (method, [`cli/commands/enum.py:38`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py#L38)) `def do_smbclient(self, line)` - Interacts with SMB shares using the `smbclient` command to perform the following operations:
- `do_smbclient_impacket` (method, [`cli/commands/enum.py:108`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py#L108)) `def do_smbclient_impacket(self, line)` - Interacts with SMB shares using the `smbclient` command to perform the following operations:
- `do_smbclient_py` (method, [`cli/commands/enum.py:178`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py#L178)) `def do_smbclient_py(self, line)` - Interacts with SMB shares using the `smbclient.py` command to perform the following operations:
- `do_smbmap` (method, [`cli/commands/enum.py:225`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py#L225)) `def do_smbmap(self, line)` - smbmap -H 10.10.10.3 [OPTIONS]
- `do_getnpusers` (method, [`cli/commands/enum.py:345`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py#L345)) `def do_getnpusers(self, line)` - sudo impacket-GetNPUsers mist.htb/ -no-pass -usersfile sessions/users.txt
- `do_psexec` (method, [`cli/commands/enum.py:390`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py#L390)) `def do_psexec(self, line)` - Executes the Impacket PSExec tool to attempt remote execution on the specified target.
- `do_psexec_py` (method, [`cli/commands/enum.py:446`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py#L446)) `def do_psexec_py(self, line)` - Executes the Impacket PSExec tool to attempt remote execution on the specified target.
- `do_rpcdump` (method, [`cli/commands/enum.py:502`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py#L502)) `def do_rpcdump(self, line)` - Executes the `rpcdump.py` script to dump RPC services from a target host.
- `do_enum4linux` (method, [`cli/commands/enum.py:528`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py#L528)) `def do_enum4linux(self, line)` - Performs enumeration of information from a target Linux/Unix system using `enum4linux`.
- `do_rpcclient` (method, [`cli/commands/enum.py:558`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py#L558)) `def do_rpcclient(self, line)` - Executes the `rpcclient` command to interact with a remote Windows system over RPC (Remote Procedure
- `CommandRejectionReason` (class, [`lazyc2/security/command_allowlist.py:36`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/security/command_allowlist.py#L36)) `class CommandRejectionReason(StrEnum)` - Why a command was rejected by :class:`CommandAllowlist`.
- `CommandDecision` (class, [`lazyc2/security/command_allowlist.py:48`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/security/command_allowlist.py#L48)) `class CommandDecision` - The outcome of a single command allowlist check.
- `to_dict` (method, [`lazyc2/security/command_allowlist.py:61`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/security/command_allowlist.py#L61)) `def to_dict(self)` - Return a JSON-serializable dict for the audit log.
- `CommandAllowlist` (class, [`lazyc2/security/command_allowlist.py:70`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/security/command_allowlist.py#L70)) `class CommandAllowlist` - Allowlist gate for the ``/api/run`` endpoint.
- `__init__` (method, [`lazyc2/security/command_allowlist.py:82`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/security/command_allowlist.py#L82)) `def __init__(self, allowed, audit_log_path)`
- `allowed` (method, [`lazyc2/security/command_allowlist.py:94`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/security/command_allowlist.py#L94)) `def allowed(self)` - Return the immutable set of allowed first tokens (lowercased).
- `check` (method, [`lazyc2/security/command_allowlist.py:98`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/security/command_allowlist.py#L98)) `def check(self, command)` - Return the :class:`CommandDecision` for ``command``.
- `_audit` (method, [`lazyc2/security/command_allowlist.py:126`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/security/command_allowlist.py#L126)) `def _audit(self, decision, command)`
- `BeaconConfig` (class, [`modules/beacon_config_builder.py:46`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py#L46)) `class BeaconConfig` - Complete beacon compile-time configuration.
- `to_gen_beacon_args` (method, [`modules/beacon_config_builder.py:119`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py#L119)) `def to_gen_beacon_args(self)` - Produce CLI arguments for gen_beacon.sh.
- `to_go_implant_vars` (method, [`modules/beacon_config_builder.py:139`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py#L139)) `def to_go_implant_vars(self)` - Produce template variables for the Go implant builder.
- `to_config_json` (method, [`modules/beacon_config_builder.py:162`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py#L162)) `def to_config_json(self)` - Produce the config.json that beacons fetch on startup.
- `to_dict` (method, [`modules/beacon_config_builder.py:187`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py#L187)) `def to_dict(self)` - Full serialization of beacon config.
- `BeaconConfigBuilder` (class, [`modules/beacon_config_builder.py:239`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py#L239)) `class BeaconConfigBuilder` - Builds BeaconConfig from payload and engine state.
- `__init__` (method, [`modules/beacon_config_builder.py:247`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py#L247)) `def __init__(self, payload)`
- `build` (method, [`modules/beacon_config_builder.py:250`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py#L250)) `def build(self, name)` - Build a complete BeaconConfig.
- `_inject_profile_engine` (method, [`modules/beacon_config_builder.py:320`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py#L320)) `def _inject_profile_engine(self, config)` - Hydrate TLS, DNS, SMB, WebSocket configs from ProfileEngine.
- `_inject_sleep_engine` (method, [`modules/beacon_config_builder.py:368`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py#L368)) `def _inject_sleep_engine(self, config)` - Hydrate sleep obfuscation config from SleepObfuscationEngine.
- `_inject_socks_engine` (method, [`modules/beacon_config_builder.py:387`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py#L387)) `def _inject_socks_engine(self, config)` - Hydrate SOCKS proxy config from SocksProxyEngine.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 66
- Cross-boundary resolved imports (EXTRACTED): 70

## Connections

- [EXTRACTED] depends_on community 6 <-> 12 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports modules/guardrails/__init__.py.
- [EXTRACTED] depends_on community 2 <-> 12 (strength 0.9): Extracted import edge crosses communities: cli/commands/c2_profile.py imports modules/c2_profile_engine.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/banner_config.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py) via `subprocess` (3 hops)
- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/_base.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/utils.py)
- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/utils.py)

## Open Questions

- Can the cycle [`utils.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/_base.py) be broken with an interface?
- What would break if the most connected file in skills/claude_md_orchestrator changed?
- Should skills/claude_md_orchestrator be split, given cohesion 0.52?

## Sources

- [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/cli/commands/enum.py)
- [`lazyc2/security/command_allowlist.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/lazyc2/security/command_allowlist.py)
- [`modules/beacon_config_builder.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/beacon_config_builder.py)
- [`modules/c2_profile_engine.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/c2_profile_engine.py)
- [`modules/guardrails/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/guardrails/__init__.py)
- [`modules/guardrails/advisories.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/guardrails/advisories.py)
- [`modules/guardrails/budget.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/guardrails/budget.py)
- [`modules/guardrails/checkpoints.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/guardrails/checkpoints.py)
- [`modules/guardrails/contracts.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/guardrails/contracts.py)
- [`modules/guardrails/harness.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/guardrails/harness.py)
- [`modules/sleep_obfuscation.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/sleep_obfuscation.py)
- [`modules/socks_proxy.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/modules/socks_proxy.py)
- [`skills/claude_md_orchestrator/__init__.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/__init__.py)
- [`skills/claude_md_orchestrator/bdd_agent.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/bdd_agent.py)
- [`skills/claude_md_orchestrator/boy_scout.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/boy_scout.py)
- [`skills/claude_md_orchestrator/cicd_agent.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/cicd_agent.py)
- [`skills/claude_md_orchestrator/config.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/config.py)
- [`skills/claude_md_orchestrator/documentation_agent.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/documentation_agent.py)
- [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/models.py)
- [`skills/claude_md_orchestrator/orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/aaa7a430f0d378dc1a5ec4ab4df89f073435af46/skills/claude_md_orchestrator/orchestrator.py)
- *... and 15 more*
