# skills/hermes-lazyown

*Community 15 | 23 files | cohesion 0.47*

## Definition

This community groups 23 file(s) rooted at `skills/hermes-lazyown` with dominant language py (cohesion 0.47). Central symbols: `AdvisoryLedger`, `CapacityEnvelope`, `CertificateAuthority`, `CheckpointLedger`, `CheckpointSerializer`, `CompactionResult`, `CompactionStrategy`, `ConfigBridge`. Core file: [`modules/lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_proxy.py) (69 symbols). Documented purpose: Browser identity sync between the operator browser and the recorder proxy.  A Chrome/Brave extension (``browser_sync_extension/``) pushes the real cookie store .

## Files

### `skills/hermes-lazyown` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/hermes-lazyown/claudemd_rules.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/claudemd_rules.py) | py | business_logic | 14 | yes |
| [`skills/hermes-lazyown/config_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/config_bridge.py) | py | infrastructure | 16 | yes |
| [`skills/hermes-lazyown/constants.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/constants.py) | py | utility | 15 | yes |
| [`skills/hermes-lazyown/executor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/executor.py) | py | utility | 13 | yes |
| [`skills/hermes-lazyown/hermes_sync.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/hermes_sync.py) | py | utility | 14 | yes |

### `modules/guardrails` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/guardrails/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/guardrails/__init__.py) | py | utility | 0 | yes |
| [`modules/guardrails/advisories.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/guardrails/advisories.py) | py | utility | 15 | yes |
| [`modules/guardrails/budget.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/guardrails/budget.py) | py | utility | 16 | yes |
| [`modules/guardrails/checkpoints.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/guardrails/checkpoints.py) | py | utility | 7 | yes |
| [`modules/guardrails/contracts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/guardrails/contracts.py) | py | utility | 10 | yes |

### `modules` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py) | py | utility | 44 | yes |
| [`modules/lazy_oob.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_oob.py) | py | utility | 18 | yes |
| [`modules/lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_proxy.py) | py | utility | 69 | yes |
| [`modules/lazyown_bprfuzzer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazyown_bprfuzzer.py) | py | utility | 22 | yes |

### `tests` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/conftest.py) | py | testing | 17 | yes |
| [`tests/test_lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_proxy.py) | py | testing | 29 | yes |
| [`tests/test_webshell_session.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_webshell_session.py) | py | testing | 12 | yes |

### `contrib/legacy` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygalazy.py) | py | utility | 7 | no |
| [`contrib/legacy/lazyhttpreverseshell.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py) | py | utility | 10 | no |

### `modules/backdoor` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/backdoor/server.c) | c | utility | 1 | no |

*... and 3 more files in this community.*


## Key Symbols

- `SamsungKnoxExploitServer` (class, [`contrib/legacy/lazygalazy.py:8`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygalazy.py#L8)) `class SamsungKnoxExploitServer(BaseHTTPRequestHandler)`
- `do_GET` (method, [`contrib/legacy/lazygalazy.py:11`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygalazy.py#L11)) `def do_GET(self)`
- `apk_bytes` (method, [`contrib/legacy/lazygalazy.py:33`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygalazy.py#L33)) `def apk_bytes(self)`
- `launch_html` (method, [`contrib/legacy/lazygalazy.py:36`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygalazy.py#L36)) `def launch_html(self)`
- `exploit_js` (method, [`contrib/legacy/lazygalazy.py:49`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygalazy.py#L49)) `def exploit_js(self)`
- `rand_word` (method, [`contrib/legacy/lazygalazy.py:93`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygalazy.py#L93)) `def rand_word(self)`
- `main` (function, [`contrib/legacy/lazygalazy.py:97`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygalazy.py#L97)) `def main()`
- `encrypt` (function, [`contrib/legacy/lazyhttpreverseshell.py:14`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py#L14)) `def encrypt(data)`
- `decrypt` (function, [`contrib/legacy/lazyhttpreverseshell.py:17`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py#L17)) `def decrypt(data)`
- `compress` (function, [`contrib/legacy/lazyhttpreverseshell.py:20`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py#L20)) `def compress(data)`
- `decompress` (function, [`contrib/legacy/lazyhttpreverseshell.py:23`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py#L23)) `def decompress(data)`
- `reverse_http_shell_client` (function, [`contrib/legacy/lazyhttpreverseshell.py:26`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py#L26)) `def reverse_http_shell_client(lhost, rhost, rport)`
- `reverse_http_shell_server` (function, [`contrib/legacy/lazyhttpreverseshell.py:50`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py#L50)) `def reverse_http_shell_server(lhost, lport)`
- `RequestHandler` (class, [`contrib/legacy/lazyhttpreverseshell.py:51`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py#L51)) `class RequestHandler(BaseHTTPRequestHandler)`
- `do_GET` (method, [`contrib/legacy/lazyhttpreverseshell.py:52`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py#L52)) `def do_GET(self)`
- `do_POST` (method, [`contrib/legacy/lazyhttpreverseshell.py:65`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py#L65)) `def do_POST(self)`
- `parse_arguments` (function, [`contrib/legacy/lazyhttpreverseshell.py:88`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py#L88)) `def parse_arguments(args)`
- `main` (function, [`modules/backdoor/server.c:10`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/backdoor/server.c#L10)) `int main()`
- `_sessions_dir` (function, [`modules/browser_sync.py:71`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py#L71)) `def _sessions_dir()` - Return the browser sync directory under sessions.
- `_profile_path` (function, [`modules/browser_sync.py:77`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py#L77)) `def _profile_path()` - Return the profile JSON path.
- `_jar_path` (function, [`modules/browser_sync.py:82`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py#L82)) `def _jar_path()` - Return the Netscape cookie jar path.
- `_rules_path` (function, [`modules/browser_sync.py:87`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py#L87)) `def _rules_path()` - Return the Match and Replace rules path.
- `_token_path` (function, [`modules/browser_sync.py:92`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py#L92)) `def _token_path()` - Return the receiver token path.
- `_sanitize_header_value` (function, [`modules/browser_sync.py:97`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py#L97)) `def _sanitize_header_value(value)` - Strip CR, LF and NUL from a header value.
- `token` (function, [`modules/browser_sync.py:112`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py#L112)) `def token(create)` - Return the receiver auth token, generating it on first use.
- `reset_token` (function, [`modules/browser_sync.py:138`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py#L138)) `def reset_token()` - Regenerate the receiver token.
- `load_profile` (function, [`modules/browser_sync.py:151`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py#L151)) `def load_profile()` - Load the last synced browser identity profile.
- `profile_stats` (function, [`modules/browser_sync.py:164`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py#L164)) `def profile_stats()` - Summarise the synced profile.
- `cookie_matches_host` (function, [`modules/browser_sync.py:183`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py#L183)) `def cookie_matches_host(cookie, host)` - Return True when a synced cookie applies to a request host.
- `cookie_matches_path` (function, [`modules/browser_sync.py:202`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py#L202)) `def cookie_matches_path(cookie, request_path)` - Return True when a synced cookie applies to one request path.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 44
- Cross-boundary resolved imports (EXTRACTED): 66

## Connections

- [EXTRACTED] depends_on community 6 <-> 15 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports modules/guardrails/__init__.py.

## Risks

- [dataflow UNCHECKED_ALLOC] [`modules/backdoor/server.c:19`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/backdoor/server.c#L19) `main` `sock`: Result of allocator stored in `sock` is never checked against NULL.

## Open Questions

- Why do 3 file(s) lack file-level docs (e.g. [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygalazy.py))? What purpose do they serve?
- What would break if the most connected file in skills/hermes-lazyown changed?
- Should skills/hermes-lazyown be split, given cohesion 0.47?

## Sources

- [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygalazy.py)
- [`contrib/legacy/lazyhttpreverseshell.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py)
- [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/backdoor/server.c)
- [`modules/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py)
- [`modules/guardrails/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/guardrails/__init__.py)
- [`modules/guardrails/advisories.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/guardrails/advisories.py)
- [`modules/guardrails/budget.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/guardrails/budget.py)
- [`modules/guardrails/checkpoints.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/guardrails/checkpoints.py)
- [`modules/guardrails/contracts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/guardrails/contracts.py)
- [`modules/guardrails/harness.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/guardrails/harness.py)
- [`modules/lazy_oob.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_oob.py)
- [`modules/lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_proxy.py)
- [`modules/lazyown_bprfuzzer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazyown_bprfuzzer.py)
- [`skills/hermes-lazyown/claudemd_rules.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/claudemd_rules.py)
- [`skills/hermes-lazyown/config_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/config_bridge.py)
- [`skills/hermes-lazyown/constants.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/constants.py)
- [`skills/hermes-lazyown/executor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/executor.py)
- [`skills/hermes-lazyown/hermes_sync.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/hermes_sync.py)
- [`skills/hermes-lazyown/mcp_server.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/mcp_server.py)
- [`skills/hermes-lazyown/output_compactor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/output_compactor.py)
- *... and 3 more*
