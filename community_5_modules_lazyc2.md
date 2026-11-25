# modules: lazyc2

*Community 5 | 95 files | cohesion 0.57*

## Definition

This community groups 95 file(s) rooted at `tests` with dominant language py (cohesion 0.57). Central symbols: `AESKeyManager`, `ApiAuthzConfig`, `ApiKey`, `ApiKeyStore`, `Artifact`, `BeaconHistoryConfig`, `BeaconPathError`, `BeaconStore`. Core file: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2.py) (283 symbols). Documented purpose: Tenant-bound API authorization for the LazyOwn C2 dashboard.  Provides API-key generation, storage, validation, and route-decorator enforcement that requires bo.

## Files

### `tests` (29 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_addon_creator.py) | py | testing | 86 | yes |
| [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_api_authz.py) | py | testing | 50 | yes |

### `modules` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/beacon_history.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/beacon_history.py) | py | utility | 6 | yes |
| [`modules/beacon_kinds.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/beacon_kinds.py) | py | utility | 5 | yes |

### `lazyc2/security` (13 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/security/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/security/__init__.py) | py | utility | 0 | no |
| [`lazyc2/security/auth.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/security/auth.py) | py | presentation | 10 | yes |

### `lazyc2/blueprints` (11 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/__init__.py) | py | presentation | 1 | yes |
| [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/addons.py) | py | presentation | 14 | yes |

### `lazyc2/extensions` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/extensions/__init__.py) | py | infrastructure | 0 | yes |
| [`lazyc2/extensions/decoy.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/extensions/decoy.py) | py | presentation | 1 | yes |

### `lazyc2/phishing` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/phishing/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/phishing/__init__.py) | py | utility | 0 | yes |

### `lazyc2` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/__init__.py) | py | utility | 0 | no |

### `skills/mcp_tools` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/collab_publish.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/skills/mcp_tools/collab_publish.py) | py | utility | 1 | yes |

### `.` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2.py) | py | presentation | 283 | no |

### `core` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py) | py | presentation | 32 | yes |

### `lazyc2/beacons` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/beacons/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/beacons/__init__.py) | py | utility | 0 | yes |

### `lazyc2/listeners` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/listeners/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/listeners/__init__.py) | py | utility | 0 | yes |

### `lazyc2/terminal` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/terminal/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/terminal/__init__.py) | py | utility | 0 | yes |

### `modules/sinks` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/sinks/event_bus.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/sinks/event_bus.py) | py | infrastructure | 1 | yes |

### `skills` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/daemon_health.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/skills/daemon_health.py) | py | utility | 16 | yes |

*... and 75 more files in this community.*


## Key Symbols

- `ApiAuthzConfig` (class, [`core/api_authz.py:57`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L57)) `class ApiAuthzConfig` - Configuration contract for the API authorization module.
- `ApiKey` (class, [`core/api_authz.py:78`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L78)) `class ApiKey` - Immutable record of a hashed API key bound to a tenant.
- `to_dict` (method, [`core/api_authz.py:97`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L97)) `def to_dict(self)`
- `from_dict` (method, [`core/api_authz.py:110`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L110)) `def from_dict(cls, data)`
- `is_expired` (method, [`core/api_authz.py:122`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L122)) `def is_expired(self)`
- `is_retired` (method, [`core/api_authz.py:127`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L127)) `def is_retired(self)`
- `has_permission` (method, [`core/api_authz.py:130`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L130)) `def has_permission(self, permission)`
- `has_all_permissions` (method, [`core/api_authz.py:133`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L133)) `def has_all_permissions(self, permissions)`
- `_warn_legacy_pruned` (function, [`core/api_authz.py:148`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L148)) `def _warn_legacy_pruned()` - Log a single rotation warning for legacy unsalted records.
- `_hash_secret` (function, [`core/api_authz.py:159`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L159)) `def _hash_secret(secret)` - Return the PBKDF2-HMAC-SHA256 record for *secret*.
- `_verify_secret` (function, [`core/api_authz.py:181`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L181)) `def _verify_secret(secret, stored_hash)` - Constant-time verification of *secret* against a PBKDF2 record.
- `_generate_token_bytes` (function, [`core/api_authz.py:211`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L211)) `def _generate_token_bytes(nbytes)` - Return a URL-safe random token string of *nbytes* random bytes.
- `ApiKeyStore` (class, [`core/api_authz.py:225`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L225)) `class ApiKeyStore` - Persistent store for tenant-scoped API keys.
- `__init__` (method, [`core/api_authz.py:235`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L235)) `def __init__(self, config)`
- `config` (method, [`core/api_authz.py:241`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L241)) `def config(self)` - The configuration this store was built with.
- `_read` (method, [`core/api_authz.py:245`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L245)) `def _read(self)`
- `_write` (method, [`core/api_authz.py:260`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L260)) `def _write(self, data)`
- `_grace_deadline` (method, [`core/api_authz.py:266`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L266)) `def _grace_deadline(self, retired_at)` - Return the timestamp after which a retired key stops validating.
- `_prune_retired` (method, [`core/api_authz.py:270`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L270)) `def _prune_retired(self, records)` - Drop retired keys whose grace window has closed.
- `list_keys` (method, [`core/api_authz.py:286`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L286)) `def list_keys(self, tenant_id)` - List all active keys, optionally filtered by *tenant_id*.
- `find_by_hash` (method, [`core/api_authz.py:298`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L298)) `def find_by_hash(self, key_hash)` - Look up a key record by its stored hash.
- `create_key` (method, [`core/api_authz.py:307`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L307)) `def create_key(self, tenant_id, label, permissions, expires_in_days)` - Create a new API key and return ``(ApiKey, plaintext_secret)``.
- `revoke_key` (method, [`core/api_authz.py:342`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L342)) `def revoke_key(self, label, tenant_id)` - Revoke every key with *label* within *tenant_id*.
- `validate_key` (method, [`core/api_authz.py:356`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L356)) `def validate_key(self, plaintext)` - Validate a plaintext API key and return the ApiKey record.
- `rotate_key` (method, [`core/api_authz.py:389`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L389)) `def rotate_key(self, label, tenant_id)` - Rotate an existing key by label. Returns the new plaintext.
- `_prune_record` (method, [`core/api_authz.py:423`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L423)) `def _prune_record(self, key_hash)` - Remove the retired record identified by *key_hash*.
- `_touch_last_used` (method, [`core/api_authz.py:431`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L431)) `def _touch_last_used(self, key_hash)` - Update ``last_used_at`` on the key record identified by *key_hash*.
- `require_api_auth` (function, [`core/api_authz.py:445`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L445)) `def require_api_auth(store, permissions, require_tenant)` - Flask-route decorator that enforces API-key + tenant authorization.
- `_extract_key` (function, [`core/api_authz.py:473`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L473)) `def _extract_key(request_obj)`
- `decorator` (function, [`core/api_authz.py:485`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py#L485)) `def decorator(f)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 237
- Cross-boundary resolved imports (EXTRACTED): 199

## Connections

- [EXTRACTED] depends_on community 2 <-> 5 (strength 0.9): Extracted import edge crosses communities: cli/commands/c2_session.py imports modules/c2_agent.py.
- [EXTRACTED] depends_on community 6 <-> 5 (strength 0.9): Extracted import edge crosses communities: cli/commands/command_and_control.py imports modules/listener_manager.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/cli/banner_config.py) -> [`modules/lazy_rbac.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/lazy_rbac.py) via `subprocess` (2 hops)
- [layer strict] [`lazyc2/blueprints/operations.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/operations.py) (presentation) -> [`lazyc2/extensions/storage.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/extensions/storage.py) (data_access)
- [layer strict] [`lazyc2/phishing/campaigns.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/phishing/campaigns.py) (presentation) -> [`lazyc2/phishing/short_urls_store.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/phishing/short_urls_store.py) (data_access)
- [layer strict] [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2.py) (presentation) -> [`lazyc2/phishing/short_urls_store.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/phishing/short_urls_store.py) (data_access)
- [layer strict] [`tests/test_addon_creator.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_addon_creator.py) (testing) -> [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/addons.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py) (presentation)
- [layer strict] [`tests/test_api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_api_authz.py) (testing) -> [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py) (presentation)

## Open Questions

- Why do 5 file(s) lack file-level docs (e.g. [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2.py))? What purpose do they serve?
- What would break if the most connected file in modules: lazyc2 changed?
- Should modules: lazyc2 be split, given cohesion 0.57?

## Sources

- [`core/api_authz.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/api_authz.py)
- [`core/session_secrets.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/core/session_secrets.py)
- [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2.py)
- [`lazyc2/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/__init__.py)
- [`lazyc2/app_factory.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/app_factory.py)
- [`lazyc2/beacons/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/beacons/__init__.py)
- [`lazyc2/beacons/store.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/beacons/store.py)
- [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/__init__.py)
- [`lazyc2/blueprints/addons.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/addons.py)
- [`lazyc2/blueprints/api.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/api.py)
- [`lazyc2/blueprints/auth.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/auth.py)
- [`lazyc2/blueprints/campaign.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/campaign.py)
- [`lazyc2/blueprints/gym.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/gym.py)
- [`lazyc2/blueprints/lazybox.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/lazybox.py)
- [`lazyc2/blueprints/loops.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/loops.py)
- [`lazyc2/blueprints/operations.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/operations.py)
- [`lazyc2/blueprints/phishing.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/phishing.py)
- [`lazyc2/blueprints/session_auth.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/blueprints/session_auth.py)
- [`lazyc2/extensions/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/extensions/__init__.py)
- [`lazyc2/extensions/decoy.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/lazyc2/extensions/decoy.py)
- *... and 75 more*
