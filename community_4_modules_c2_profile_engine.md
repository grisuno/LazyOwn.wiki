# modules: c2_profile_engine

*Community 4 | 130 files | cohesion 0.42*

## Definition

This community groups 130 file(s) rooted at `modules` with dominant language py (cohesion 0.42). Central symbols: `AESdecrypt`, `AESencrypt`, `AtomicResolver`, `AtomicTest`, `AuthError`, `AutoCryptoConfig`, `AutoCryptoEngine`, `AutoCryptoSaltError`. Core file: [`tests/test_lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_handoff.py) (113 symbols). Documented purpose: Automatic encryption of sensitive session data on app open/close.  Before this module the operator had to manually run ``lazyenc.py encrypt`` and ``lazyenc.py d.

## Files

### `modules` (50 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/ad_training_lab.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ad_training_lab.py) | py | utility | 24 | yes |
| [`modules/atomic_cli.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_cli.py) | py | utility | 13 | yes |
| [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_exploit_bridge.py) | py | utility | 4 | yes |

### `tests` (38 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_aes_key_propagation.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_aes_key_propagation.py) | py | testing | 12 | yes |
| [`tests/test_atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_atomic_exploit_bridge.py) | py | testing | 55 | yes |

### `core` (18 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/__init__.py) | py | utility | 0 | yes |
| [`core/autonomous.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/autonomous.py) | py | utility | 3 | yes |

### `cli/commands` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/bof_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/bof_registry.py) | py | utility | 20 | yes |
| [`cli/commands/c2_session.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/c2_session.py) | py | utility | 19 | yes |

### `modules/sinks` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/sinks/beacon_dispatch.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/beacon_dispatch.py) | py | utility | 3 | yes |
| [`modules/sinks/c2_surfaces.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/c2_surfaces.py) | py | utility | 1 | yes |

### `modules/atomic_exploit` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/atomic_exploit/evidence.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_exploit/evidence.py) | py | utility | 4 | yes |
| [`modules/atomic_exploit/executor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_exploit/executor.py) | py | utility | 9 | yes |

### `skills/mcp_tools` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/atomic_clean.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/atomic_clean.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/atomic_shell.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/atomic_shell.py) | py | utility | 1 | yes |

### `cli` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py) | py | utility | 21 | yes |
| [`cli/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/scope_guard.py) | py | utility | 15 | yes |

### `modules/loop` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/channel_secrets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/channel_secrets.py) | py | utility | 3 | yes |
| [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_verdict.py) | py | utility | 14 | no |

### `lazyc2/security` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/security/token_gate.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/security/token_gate.py) | py | presentation | 18 | yes |

*... and 110 more files in this community.*


## Key Symbols

- `AutoCryptoSaltError` (class, [`cli/auto_crypto.py:62`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L62)) `class AutoCryptoSaltError(RuntimeError)` - Raised when the PBKDF2 salt cannot be durably loaded or created.
- `AutoCryptoConfig` (class, [`cli/auto_crypto.py:67`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L67)) `class AutoCryptoConfig` - Centralised configuration for automatic session encryption.
- `AutoCryptoEngine` (class, [`cli/auto_crypto.py:107`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L107)) `class AutoCryptoEngine` - Encrypt and decrypt sensitive session files with a derived key.
- `__init__` (method, [`cli/auto_crypto.py:115`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L115)) `def __init__(self, config)`
- `enabled` (method, [`cli/auto_crypto.py:120`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L120)) `def enabled(self)` - Whether the engine performs any I/O.
- `is_encrypted` (method, [`cli/auto_crypto.py:125`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L125)) `def is_encrypted(self)` - Check whether session data appears encrypted.
- `_is_excluded` (method, [`cli/auto_crypto.py:154`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L154)) `def _is_excluded(self, path)` - Return True when an operational artefact must stay plaintext.
- `encrypt_session` (method, [`cli/auto_crypto.py:165`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L165)) `def encrypt_session(self)` - Encrypt all protected session files.
- `_encrypt_pass` (method, [`cli/auto_crypto.py:189`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L189)) `def _encrypt_pass(self, password)` - Run one encrypt pass while the session lock is held.
- `decrypt_session` (method, [`cli/auto_crypto.py:242`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L242)) `def decrypt_session(self)` - Decrypt all protected session files.
- `_decrypt_pass` (method, [`cli/auto_crypto.py:266`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L266)) `def _decrypt_pass(self, password)` - Run one decrypt pass while the session lock is held.
- `_build_legacy_cipher` (method, [`cli/auto_crypto.py:368`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L368)) `def _build_legacy_cipher(self, salt)` - Build a Fernet cipher for the deprecated ``lazyown:<operator>`` key.
- `_decrypt_legacy` (method, [`cli/auto_crypto.py:391`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L391)) `def _decrypt_legacy(self, legacy_cipher, encrypted_data, path)` - Decrypt one file with the legacy cipher, warning once on success.
- `has_password` (method, [`cli/auto_crypto.py:419`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L419)) `def has_password(self)` - Return True when the configured provider yields a password now.
- `_get_password` (method, [`cli/auto_crypto.py:431`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L431)) `def _get_password(self)`
- `_load_or_create_salt` (method, [`cli/auto_crypto.py:440`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L440)) `def _load_or_create_salt(self)` - Load the persisted PBKDF2 salt or create it durably, fail-closed.
- `_derive_key` (method, [`cli/auto_crypto.py:485`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L485)) `def _derive_key(password, salt)`
- `build_password_provider_from_cli_login` (function, [`cli/auto_crypto.py:491`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L491)) `def build_password_provider_from_cli_login(sessions_dir)` - Return the at-rest password provider for session encryption.
- `_provider` (function, [`cli/auto_crypto.py:513`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L513)) `def _provider()`
- `build_legacy_password_provider` (function, [`cli/auto_crypto.py:521`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L521)) `def build_legacy_password_provider()` - Return a READ-ONLY provider yielding the deprecated ``lazyown:<operator>``.
- `_provider` (function, [`cli/auto_crypto.py:532`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py#L532)) `def _provider()`
- `BofMarketplaceCommandSet` (class, [`cli/commands/bof_registry.py:44`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/bof_registry.py#L44)) `class BofMarketplaceCommandSet(LazyOwnCommandSet)` - BOF marketplace: search, install, stage, deploy and run BOFs on beacons.
- `_ensure_staging_dir` (method, [`cli/commands/bof_registry.py:51`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/bof_registry.py#L51)) `def _ensure_staging_dir()` - Create and return the BOF staging directory path.
- `_stage_bof` (method, [`cli/commands/bof_registry.py:56`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/bof_registry.py#L56)) `def _stage_bof(self, bof_name)` - Stage a compiled BOF via the delivery service.
- `do_bof_search` (method, [`cli/commands/bof_registry.py:87`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/bof_registry.py#L87)) `def do_bof_search(self, line)` - Search the BOF catalog by keyword.
- `do_bof_info` (method, [`cli/commands/bof_registry.py:108`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/bof_registry.py#L108)) `def do_bof_info(self, line)` - Show detailed information about a BOF.
- `do_bof_install` (method, [`cli/commands/bof_registry.py:143`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/bof_registry.py#L143)) `def do_bof_install(self, line)` - Install and stage BOFs for beacon delivery.
- `do_bof_stage` (method, [`cli/commands/bof_registry.py:171`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/bof_registry.py#L171)) `def do_bof_stage(self, line)` - Stage a BOF artifact through its lazyaddon beacon client.
- `do_bof_run` (method, [`cli/commands/bof_registry.py:191`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/bof_registry.py#L191)) `def do_bof_run(self, line)` - Execute a BOF on a connected beacon.
- `do_bof_train` (method, [`cli/commands/bof_registry.py:248`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/bof_registry.py#L248)) `def do_bof_train(self, line)` - Run a sequence of BOFs over one beacon, awaiting each result.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 575
- Cross-boundary resolved imports (EXTRACTED): 694

## Connections

- [EXTRACTED] depends_on community 2 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/aliases.py imports core/config.py.
- [EXTRACTED] depends_on community 6 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports modules/chain_approval.py.
- [EXTRACTED] depends_on community 4 <-> 0 (strength 0.9): Extracted import edge crosses communities: cli/auto_crypto.py imports core/atomic_store.py.
- [EXTRACTED] depends_on community 3 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/command_registration.py imports core/safe_exec.py.
- [EXTRACTED] depends_on community 11 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/commands/active_directory.py imports core/validators.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/safe_exec.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/cli_auth.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/secrets.py) via `subprocess` (2 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`core/paths.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/paths.py) via `subprocess` (3 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/credential_vault.py) via `subprocess` (3 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/errors.py) via `subprocess` (3 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`core/validators.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/validators.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/crypto.py) via `subprocess` (4 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`core/c2_keyring.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/c2_keyring.py) via `subprocess` (4 hops)
- [cycle] [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py) -> [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py) -> [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/beacon_loop.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_orchestrator.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)
- [cycle] [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py) -> [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py) -> [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/beacon_loop.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py) -> [`modules/harness.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/harness.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)
- [cycle] [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py) -> [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py) -> [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/beacon_loop.py) -> [`modules/mrhyde_deploy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/mrhyde_deploy.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)
- [cycle] [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/auto_registry.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py) -> [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_core.py) -> [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_verdict.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/auto_registry.py)
- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py) -> [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py) -> [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/secrets.py) -> [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/errors.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/_base.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py)

## Open Questions

- Why do 4 file(s) lack file-level docs (e.g. [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_verdict.py))? What purpose do they serve?
- Can the cycle [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py) -> [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py) -> [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/beacon_loop.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_orchestrator.py) be broken with an interface?
- What would break if the most connected file in modules: c2_profile_engine changed?
- Should modules: c2_profile_engine be split, given cohesion 0.42?

## Sources

- [`cli/auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/auto_crypto.py)
- [`cli/commands/bof_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/bof_registry.py)
- [`cli/commands/c2_session.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/c2_session.py)
- [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/command_and_control.py)
- [`cli/commands/dns_exfil.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/dns_exfil.py)
- [`cli/commands/mobile_macos.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/mobile_macos.py)
- [`cli/scope_guard.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/scope_guard.py)
- [`cli/scope_shell.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/scope_shell.py)
- [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/__init__.py)
- [`core/autonomous.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/autonomous.py)
- [`core/c2_keyring.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/c2_keyring.py)
- [`core/command_scope.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/command_scope.py)
- [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py)
- [`core/credential_vault.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/credential_vault.py)
- [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/crypto.py)
- [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/errors.py)
- [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/hardening.py)
- [`core/network.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/network.py)
- [`core/paths.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/paths.py)
- [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/process.py)
- *... and 110 more*
