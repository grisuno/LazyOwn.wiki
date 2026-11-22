# skills/claude_md_orchestrator

*Community 11 | 29 files | cohesion 0.64*

## Definition

This community groups 29 file(s) rooted at `skills/claude_md_orchestrator` with dominant language py (cohesion 0.64). Central symbols: `BddResult`, `BindAddressResolver`, `BprfuzzerIdentitySpec`, `CheckResult`, `CheckpointSerializer`, `CicdResult`, `CicleState`, `CicleStateFile`. Core file: [`tests/test_security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/tests/test_security_sanitizers.py) (51 symbols). Documented purpose: Local OOB canary for blind SSRF/RCE detection.  Starts an HTTP listener bound to the operator's ``lhost`` and serves unique token paths (``/oob/<token>``). Atta.

## Files

### `skills/claude_md_orchestrator` (12 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/claude_md_orchestrator/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/__init__.py) | py | utility | 0 | yes |
| [`skills/claude_md_orchestrator/bdd_agent.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/bdd_agent.py) | py | utility | 8 | yes |
| [`skills/claude_md_orchestrator/boy_scout.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/boy_scout.py) | py | utility | 5 | yes |
| [`skills/claude_md_orchestrator/cicd_agent.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/cicd_agent.py) | py | utility | 7 | yes |
| [`skills/claude_md_orchestrator/config.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/config.py) | py | infrastructure | 15 | yes |

### `skills/hermes-lazyown` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/hermes-lazyown/claudemd_rules.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/hermes-lazyown/claudemd_rules.py) | py | business_logic | 14 | yes |
| [`skills/hermes-lazyown/config_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/hermes-lazyown/config_bridge.py) | py | infrastructure | 16 | yes |
| [`skills/hermes-lazyown/constants.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/hermes-lazyown/constants.py) | py | utility | 15 | yes |
| [`skills/hermes-lazyown/executor.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/hermes-lazyown/executor.py) | py | utility | 13 | yes |
| [`skills/hermes-lazyown/hermes_sync.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/hermes-lazyown/hermes_sync.py) | py | utility | 14 | yes |

### `modules` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/exploitdb_c_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/exploitdb_c_bridge.py) | py | utility | 8 | no |
| [`modules/lazy_oob.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_oob.py) | py | utility | 18 | yes |
| [`modules/lazyown_bprfuzzer.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazyown_bprfuzzer.py) | py | utility | 15 | yes |
| [`modules/security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/security_sanitizers.py) | py | utility | 26 | yes |

### `contrib/legacy` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazygalazy.py) | py | utility | 7 | no |
| [`contrib/legacy/lazyhttpreverseshell.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazyhttpreverseshell.py) | py | utility | 10 | no |

### `tests` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_bprfuzzer_identity.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/tests/test_bprfuzzer_identity.py) | py | testing | 10 | yes |
| [`tests/test_security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/tests/test_security_sanitizers.py) | py | testing | 51 | yes |

### `.` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`pwntomate.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/pwntomate.py) | py | utility | 3 | yes |

### `modules/backdoor` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/backdoor/server.c) | c | utility | 1 | no |

*... and 9 more files in this community.*


## Key Symbols

- `SamsungKnoxExploitServer` (class, [`contrib/legacy/lazygalazy.py:8`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazygalazy.py#L8)) `class SamsungKnoxExploitServer(BaseHTTPRequestHandler)`
- `do_GET` (method, [`contrib/legacy/lazygalazy.py:11`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazygalazy.py#L11)) `def do_GET(self)`
- `apk_bytes` (method, [`contrib/legacy/lazygalazy.py:33`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazygalazy.py#L33)) `def apk_bytes(self)`
- `launch_html` (method, [`contrib/legacy/lazygalazy.py:36`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazygalazy.py#L36)) `def launch_html(self)`
- `exploit_js` (method, [`contrib/legacy/lazygalazy.py:49`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazygalazy.py#L49)) `def exploit_js(self)`
- `rand_word` (method, [`contrib/legacy/lazygalazy.py:93`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazygalazy.py#L93)) `def rand_word(self)`
- `main` (function, [`contrib/legacy/lazygalazy.py:97`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazygalazy.py#L97)) `def main()`
- `encrypt` (function, [`contrib/legacy/lazyhttpreverseshell.py:14`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazyhttpreverseshell.py#L14)) `def encrypt(data)`
- `decrypt` (function, [`contrib/legacy/lazyhttpreverseshell.py:17`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazyhttpreverseshell.py#L17)) `def decrypt(data)`
- `compress` (function, [`contrib/legacy/lazyhttpreverseshell.py:20`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazyhttpreverseshell.py#L20)) `def compress(data)`
- `decompress` (function, [`contrib/legacy/lazyhttpreverseshell.py:23`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazyhttpreverseshell.py#L23)) `def decompress(data)`
- `reverse_http_shell_client` (function, [`contrib/legacy/lazyhttpreverseshell.py:26`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazyhttpreverseshell.py#L26)) `def reverse_http_shell_client(lhost, rhost, rport)`
- `reverse_http_shell_server` (function, [`contrib/legacy/lazyhttpreverseshell.py:50`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazyhttpreverseshell.py#L50)) `def reverse_http_shell_server(lhost, lport)`
- `RequestHandler` (class, [`contrib/legacy/lazyhttpreverseshell.py:51`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazyhttpreverseshell.py#L51)) `class RequestHandler(BaseHTTPRequestHandler)`
- `do_GET` (method, [`contrib/legacy/lazyhttpreverseshell.py:52`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazyhttpreverseshell.py#L52)) `def do_GET(self)`
- `do_POST` (method, [`contrib/legacy/lazyhttpreverseshell.py:65`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazyhttpreverseshell.py#L65)) `def do_POST(self)`
- `parse_arguments` (function, [`contrib/legacy/lazyhttpreverseshell.py:88`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazyhttpreverseshell.py#L88)) `def parse_arguments(args)`
- `main` (function, [`modules/backdoor/server.c:10`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/backdoor/server.c#L10)) `int main()`
- `_load_csv` (function, [`modules/exploitdb_c_bridge.py:18`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/exploitdb_c_bridge.py#L18)) `def _load_csv()`
- `_read` (function, [`modules/exploitdb_c_bridge.py:25`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/exploitdb_c_bridge.py#L25)) `def _read(edb_file)`
- `scan_c` (function, [`modules/exploitdb_c_bridge.py:33`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/exploitdb_c_bridge.py#L33)) `def scan_c(limit, platform, skip_existing)`
- `_flags` (function, [`modules/exploitdb_c_bridge.py:75`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/exploitdb_c_bridge.py#L75)) `def _flags(src)`
- `gen_c_yaml_compile_on_use` (function, [`modules/exploitdb_c_bridge.py:90`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/exploitdb_c_bridge.py#L90)) `def gen_c_yaml_compile_on_use(item)`
- `gen_batch` (function, [`modules/exploitdb_c_bridge.py:135`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/exploitdb_c_bridge.py#L135)) `def gen_batch(limit)`
- `compile_batch` (function, [`modules/exploitdb_c_bridge.py:149`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/exploitdb_c_bridge.py#L149)) `def compile_batch(limit)`
- `gen_c_yaml` (function, [`modules/exploitdb_c_bridge.py:153`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/exploitdb_c_bridge.py#L153)) `def gen_c_yaml(item, binpath, wrapper)`
- `OobHit` (class, [`modules/lazy_oob.py:41`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_oob.py#L41)) `class OobHit` - One callback observed by the canary.
- `as_dict` (method, [`modules/lazy_oob.py:51`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_oob.py#L51)) `def as_dict(self)` - Return the JSON-serialisable row.
- `_CanaryHandler` (class, [`modules/lazy_oob.py:63`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_oob.py#L63)) `class _CanaryHandler(BaseHTTPRequestHandler)` - Record-only request handler: no parsing, no proxying, no exec.
- `_record` (method, [`modules/lazy_oob.py:66`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_oob.py#L66)) `def _record(self)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 52
- Cross-boundary resolved imports (EXTRACTED): 29

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/commands/_base.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/utils.py)
- [cycle] [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/commands/enum.py) -> [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/utils.py)
- [dataflow UNCHECKED_ALLOC] [`modules/backdoor/server.c:19`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/backdoor/server.c#L19) `main` `sock`: Result of allocator stored in `sock` is never checked against NULL.

## Open Questions

- Why do 4 file(s) lack file-level docs (e.g. [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazygalazy.py))? What purpose do they serve?
- Can the cycle [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/utils.py) -> [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/parser.py) -> [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/models.py) -> [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/commands/enum.py) -> [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/cli/commands/_base.py) be broken with an interface?
- What would break if the most connected file in skills/claude_md_orchestrator changed?
- Should skills/claude_md_orchestrator be split, given cohesion 0.64?

## Sources

- [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazygalazy.py)
- [`contrib/legacy/lazyhttpreverseshell.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/contrib/legacy/lazyhttpreverseshell.py)
- [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/backdoor/server.c)
- [`modules/exploitdb_c_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/exploitdb_c_bridge.py)
- [`modules/lazy_oob.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_oob.py)
- [`modules/lazyown_bprfuzzer.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazyown_bprfuzzer.py)
- [`modules/security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/security_sanitizers.py)
- [`pwntomate.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/pwntomate.py)
- [`skills/claude_md_orchestrator/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/__init__.py)
- [`skills/claude_md_orchestrator/bdd_agent.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/bdd_agent.py)
- [`skills/claude_md_orchestrator/boy_scout.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/boy_scout.py)
- [`skills/claude_md_orchestrator/cicd_agent.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/cicd_agent.py)
- [`skills/claude_md_orchestrator/config.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/config.py)
- [`skills/claude_md_orchestrator/documentation_agent.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/documentation_agent.py)
- [`skills/claude_md_orchestrator/models.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/models.py)
- [`skills/claude_md_orchestrator/orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/orchestrator.py)
- [`skills/claude_md_orchestrator/parser.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/parser.py)
- [`skills/claude_md_orchestrator/sdd_agent.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/sdd_agent.py)
- [`skills/claude_md_orchestrator/tdd_agent.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/tdd_agent.py)
- [`skills/claude_md_orchestrator/validators.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/claude_md_orchestrator/validators.py)
- *... and 9 more*
