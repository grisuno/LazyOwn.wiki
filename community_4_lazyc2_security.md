# lazyc2/security

*Community 4 | 63 files | cohesion 0.56*

## Definition

This community groups 63 file(s) rooted at `tests` with dominant language py (cohesion 0.56). Central symbols: `AESKeyManager`, `AESdecrypt`, `AESencrypt`, `AddonCreatorConfig`, `AddonDraft`, `AddonStore`, `AddonValidationError`, `AddonValidator`. Core file: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2.py) (263 symbols). Documented purpose: Automatic encryption of sensitive session data on app open/close.  Before this module the operator had to manually run ``lazyenc.py encrypt`` and ``lazyenc.py d.

## Files

### `tests` (22 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_addon_creator.py) | py | testing | 86 | yes |
| [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) | py | testing | 48 | yes |

### `lazyc2/security` (10 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/security/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/security/__init__.py) | py | utility | 0 | no |
| [`lazyc2/security/command_allowlist.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/security/command_allowlist.py) | py | utility | 8 | yes |

### `lazyc2/blueprints` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/blueprints/__init__.py) | py | utility | 0 | yes |
| [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/blueprints/addons.py) | py | presentation | 14 | yes |

### `modules` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/beacon_history.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/beacon_history.py) | py | utility | 7 | yes |
| [`modules/compliance.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/compliance.py) | py | utility | 25 | yes |

### `lazyc2` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/__init__.py) | py | utility | 0 | no |
| [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/addon_creator.py) | py | utility | 38 | yes |

### `lazyc2/extensions` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/extensions/__init__.py) | py | infrastructure | 0 | yes |
| [`lazyc2/extensions/decoy.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/extensions/decoy.py) | py | presentation | 1 | yes |

### `core` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) | py | presentation | 31 | yes |
| [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/crypto.py) | py | utility | 7 | yes |

### `static/js` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`static/js/socket.io-4.0.0.min.js`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/static/js/socket.io-4.0.0.min.js) | js | utility | 32 | yes |
| [`static/js/socket.io-4.3.2.min.js`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/static/js/socket.io-4.3.2.min.js) | js | utility | 15 | yes |

### `.` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2.py) | py | presentation | 263 | no |

### `cli` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py) | py | utility | 12 | yes |

### `modules/rootkit` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/rootkit/rootkit.c`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/rootkit/rootkit.c) | c | utility | 13 | yes |

### `skills` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/daemon_health.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/daemon_health.py) | py | utility | 16 | yes |

*... and 43 more files in this community.*


## Key Symbols

- `AutoCryptoConfig` (class, [`cli/auto_crypto.py:48`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py#L48)) `class AutoCryptoConfig` - Centralised configuration for automatic session encryption.
- `AutoCryptoEngine` (class, [`cli/auto_crypto.py:77`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py#L77)) `class AutoCryptoEngine` - Encrypt and decrypt sensitive session files with a derived key.
- `__init__` (method, [`cli/auto_crypto.py:85`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py#L85)) `def __init__(self, config)`
- `enabled` (method, [`cli/auto_crypto.py:90`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py#L90)) `def enabled(self)` - Whether the engine performs any I/O.
- `is_encrypted` (method, [`cli/auto_crypto.py:95`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py#L95)) `def is_encrypted(self)` - Check whether session data appears encrypted.
- `encrypt_session` (method, [`cli/auto_crypto.py:124`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py#L124)) `def encrypt_session(self)` - Encrypt all protected session files.
- `decrypt_session` (method, [`cli/auto_crypto.py:174`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py#L174)) `def decrypt_session(self)` - Decrypt all protected session files.
- `_get_password` (method, [`cli/auto_crypto.py:239`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py#L239)) `def _get_password(self)`
- `_load_or_create_salt` (method, [`cli/auto_crypto.py:248`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py#L248)) `def _load_or_create_salt(self)`
- `_derive_key` (method, [`cli/auto_crypto.py:279`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py#L279)) `def _derive_key(password, salt)`
- `build_password_provider_from_cli_login` (method, [`cli/auto_crypto.py:285`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py#L285)) `def build_password_provider_from_cli_login()` - Return a password provider that reads the CLI login session.
- `_provider` (method, [`cli/auto_crypto.py:298`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py#L298)) `def _provider()`
- `ApiAuthzConfig` (class, [`core/api_authz.py:54`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L54)) `class ApiAuthzConfig` - Configuration contract for the API authorization module.
- `ApiKey` (class, [`core/api_authz.py:75`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L75)) `class ApiKey` - Immutable record of a hashed API key bound to a tenant.
- `to_dict` (method, [`core/api_authz.py:94`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L94)) `def to_dict(self)`
- `from_dict` (method, [`core/api_authz.py:107`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L107)) `def from_dict(cls, data)`
- `is_expired` (method, [`core/api_authz.py:119`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L119)) `def is_expired(self)`
- `is_retired` (method, [`core/api_authz.py:124`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L124)) `def is_retired(self)`
- `has_permission` (method, [`core/api_authz.py:127`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L127)) `def has_permission(self, permission)`
- `has_all_permissions` (method, [`core/api_authz.py:130`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L130)) `def has_all_permissions(self, permissions)`
- `_hash_secret` (method, [`core/api_authz.py:137`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L137)) `def _hash_secret(secret)` - Return the SHA-256 hex digest of *secret*.
- `_verify_secret` (method, [`core/api_authz.py:142`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L142)) `def _verify_secret(secret, stored_hash)` - Constant-time comparison of *secret* against *stored_hash*.
- `_generate_token_bytes` (method, [`core/api_authz.py:147`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L147)) `def _generate_token_bytes(nbytes)` - Return a URL-safe random token string of *nbytes* random bytes.
- `ApiKeyStore` (class, [`core/api_authz.py:161`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L161)) `class ApiKeyStore` - Persistent store for tenant-scoped API keys.
- `__init__` (method, [`core/api_authz.py:170`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L170)) `def __init__(self, config)`
- `config` (method, [`core/api_authz.py:176`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L176)) `def config(self)` - The configuration this store was built with.
- `_read` (method, [`core/api_authz.py:180`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L180)) `def _read(self)`
- `_write` (method, [`core/api_authz.py:191`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L191)) `def _write(self, data)`
- `_grace_deadline` (method, [`core/api_authz.py:197`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L197)) `def _grace_deadline(self, retired_at)` - Return the timestamp after which a retired key stops validating.
- `_prune_retired` (method, [`core/api_authz.py:201`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py#L201)) `def _prune_retired(self, records)` - Drop retired keys whose grace window has closed.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 155
- Cross-boundary resolved imports (EXTRACTED): 144

## Connections

- [EXTRACTED] depends_on community 4 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/auto_crypto.py imports core/logging.py.
- [EXTRACTED] depends_on community 4 <-> 9 (strength 0.9): Extracted import edge crosses communities: cli/auto_crypto.py imports modules/cli_auth.py.
- [EXTRACTED] depends_on community 0 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/commands/command_and_control_migrated.py imports modules/listener_manager.py.
- [EXTRACTED] depends_on community 7 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/commands/phishing_wizard.py imports modules/phishing_orchestrator.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/banner_config.py) -> [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/lazy_rbac.py) via `subprocess` (2 hops)
- [layer strict] [`lazyc2/blueprints/operations.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/blueprints/operations.py) (presentation) -> [`lazyc2/extensions/storage.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/extensions/storage.py) (data_access)
- [layer strict] [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_addon_creator.py) (testing) -> [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/blueprints/addons.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py) (presentation)

## Open Questions

- Why do 4 file(s) lack file-level docs (e.g. [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2.py))? What purpose do they serve?
- What would break if the most connected file in lazyc2/security changed?
- Should lazyc2/security be split, given cohesion 0.56?

## Sources

- [`cli/auto_crypto.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/auto_crypto.py)
- [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/api_authz.py)
- [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/crypto.py)
- [`core/protocols.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/protocols.py)
- [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2.py)
- [`lazyc2/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/__init__.py)
- [`lazyc2/addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/addon_creator.py)
- [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/app_factory.py)
- [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/blueprints/__init__.py)
- [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/blueprints/addons.py)
- [`lazyc2/blueprints/api.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/blueprints/api.py)
- [`lazyc2/blueprints/api_v1.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/blueprints/api_v1.py)
- [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/blueprints/auth.py)
- [`lazyc2/blueprints/operations.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/blueprints/operations.py)
- [`lazyc2/blueprints/session_auth.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/blueprints/session_auth.py)
- [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/extensions/__init__.py)
- [`lazyc2/extensions/decoy.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/extensions/decoy.py)
- [`lazyc2/extensions/storage.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/extensions/storage.py)
- [`lazyc2/extensions/users.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/extensions/users.py)
- [`lazyc2/models.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2/models.py)
- *... and 43 more*
