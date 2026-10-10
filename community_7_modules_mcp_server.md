# modules: mcp_server

*Community 7 | 30 files | cohesion 0.70*

## Definition

This community groups 30 file(s) rooted at `modules` with dominant language py (cohesion 0.70). Central symbols: `Anchor`, `ArtexCommandSet`, `AssetGraph`, `AssetNode`, `AutonomousLoop`, `BindAddressResolver`, `CheckpointSerializer`, `CommandRedactor`. Core file: [`tests/test_security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_security_sanitizers.py) (45 symbols). Documented purpose: ARTEX port operations surfaced as CLI commands.  Exposes the ten ported contracts through a single CommandSet so operators inspect intercept rules, traffic, evi.

## Files

### `modules` (12 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/__init__.py) | py | utility | 0 | no |
| [`modules/asset_graph.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/asset_graph.py) | py | utility | 15 | yes |
| [`modules/autonomous_loop.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/autonomous_loop.py) | py | utility | 22 | yes |
| [`modules/evidence.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/evidence.py) | py | utility | 10 | yes |
| [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/finding_lifecycle.py) | py | utility | 12 | yes |

### `skills/hermes-lazyown` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/hermes-lazyown/claudemd_rules.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/hermes-lazyown/claudemd_rules.py) | py | business_logic | 14 | yes |
| [`skills/hermes-lazyown/config_bridge.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/hermes-lazyown/config_bridge.py) | py | infrastructure | 16 | yes |
| [`skills/hermes-lazyown/constants.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/hermes-lazyown/constants.py) | py | utility | 15 | yes |
| [`skills/hermes-lazyown/executor.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/hermes-lazyown/executor.py) | py | utility | 13 | yes |

### `tests` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_artex_ports_c01_c03.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_artex_ports_c01_c03.py) | py | testing | 7 | yes |
| [`tests/test_artex_ports_c04_c10.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_artex_ports_c04_c10.py) | py | testing | 8 | yes |
| [`tests/test_security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_security_sanitizers.py) | py | testing | 45 | yes |

### `cli/commands` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/artex.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/artex.py) | py | utility | 2 | yes |
| [`cli/commands/phishing_wizard.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py) | py | utility | 17 | yes |

### `contrib/legacy` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazygalazy.py) | py | utility | 7 | no |
| [`contrib/legacy/lazyhttpreverseshell.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazyhttpreverseshell.py) | py | utility | 10 | no |

### `skills` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/lazyown_artex_bridge.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_artex_bridge.py) | py | utility | 6 | yes |
| [`skills/lazyown_mcp_opencode.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp_opencode.py) | py | utility | 3 | yes |

### `.` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`pwntomate.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/pwntomate.py) | py | utility | 3 | yes |

### `modules/backdoor` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/backdoor/server.c) | c | utility | 1 | no |

*... and 10 more files in this community.*


## Key Symbols

- `ArtexCommandSet` (class, [`cli/commands/artex.py:16`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/artex.py#L16)) `class ArtexCommandSet(LazyOwnCommandSet)` - Inspect ARTEX ported subsystems from the shell.
- `do_artex` (method, [`cli/commands/artex.py:23`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/artex.py#L23)) `def do_artex(self, line)` - Show ARTEX port subsystem status.
- `PhishingWizardCommandSet` (class, [`cli/commands/phishing_wizard.py:183`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L183)) `class PhishingWizardCommandSet(LazyOwnCommandSet)` - End-to-end phishing campaign wizard.
- `do_phish_wizard` (method, [`cli/commands/phishing_wizard.py:190`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L190)) `def do_phish_wizard(self, line)` - Interactive end-to-end phishing campaign wizard.
- `do_phish_serve` (method, [`cli/commands/phishing_wizard.py:361`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L361)) `def do_phish_serve(self, line)` - Start a lightweight HTTP server for phishing landing pages.
- `PhishingHandler` (class, [`cli/commands/phishing_wizard.py:388`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L388)) `class PhishingHandler(BaseHTTPRequestHandler)`
- `log_message` (method, [`cli/commands/phishing_wizard.py:389`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L389)) `def log_message(self, format)`
- `do_GET` (method, [`cli/commands/phishing_wizard.py:392`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L392)) `def do_GET(self)`
- `do_POST` (method, [`cli/commands/phishing_wizard.py:407`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L407)) `def do_POST(self)`
- `do_OPTIONS` (method, [`cli/commands/phishing_wizard.py:427`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L427)) `def do_OPTIONS(self)`
- `do_phish_report` (method, [`cli/commands/phishing_wizard.py:443`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L443)) `def do_phish_report(self, line)` - Show campaign results and captured credentials.
- `_profile_targets` (method, [`cli/commands/phishing_wizard.py:510`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L510)) `def _profile_targets(domain)` - Generate target email addresses from common role prefixes.
- `_save_targets` (method, [`cli/commands/phishing_wizard.py:522`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L522)) `def _save_targets(campaign_dir, targets)` - Save target list to disk.
- `_log_click` (method, [`cli/commands/phishing_wizard.py:533`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L533)) `def _log_click(campaign_dir, ip, user_agent)` - Log a click event.
- `_ensure_session_key` (method, [`cli/commands/phishing_wizard.py:551`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L551)) `def _ensure_session_key()` - Provision a machine-local secret key for credential encryption.
- `_log_credentials` (method, [`cli/commands/phishing_wizard.py:569`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L569)) `def _log_credentials(campaign_dir, email, password, ip)` - Log captured credentials encrypted at rest and hashed in the audit log.
- `_send_smtp_email` (method, [`cli/commands/phishing_wizard.py:603`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L603)) `def _send_smtp_email(server, port, username, password, to_email, from_addr, subj` - Send an email via SMTP.
- `do_phisher` (method, [`cli/commands/phishing_wizard.py:637`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L637)) `def do_phisher(self, line)` - Launch a phishing campaign against a target domain.
- `_extract_flag` (method, [`cli/commands/phishing_wizard.py:702`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py#L702)) `def _extract_flag(args, flag)` - Extract a ``--flag <value>`` pair from a list of arguments.
- `SamsungKnoxExploitServer` (class, [`contrib/legacy/lazygalazy.py:8`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazygalazy.py#L8)) `class SamsungKnoxExploitServer(BaseHTTPRequestHandler)`
- `do_GET` (method, [`contrib/legacy/lazygalazy.py:11`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazygalazy.py#L11)) `def do_GET(self)`
- `apk_bytes` (method, [`contrib/legacy/lazygalazy.py:33`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazygalazy.py#L33)) `def apk_bytes(self)`
- `launch_html` (method, [`contrib/legacy/lazygalazy.py:36`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazygalazy.py#L36)) `def launch_html(self)`
- `exploit_js` (method, [`contrib/legacy/lazygalazy.py:49`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazygalazy.py#L49)) `def exploit_js(self)`
- `rand_word` (method, [`contrib/legacy/lazygalazy.py:93`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazygalazy.py#L93)) `def rand_word(self)`
- `main` (method, [`contrib/legacy/lazygalazy.py:97`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazygalazy.py#L97)) `def main()`
- `encrypt` (function, [`contrib/legacy/lazyhttpreverseshell.py:14`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazyhttpreverseshell.py#L14)) `def encrypt(data)`
- `decrypt` (function, [`contrib/legacy/lazyhttpreverseshell.py:17`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazyhttpreverseshell.py#L17)) `def decrypt(data)`
- `compress` (function, [`contrib/legacy/lazyhttpreverseshell.py:20`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazyhttpreverseshell.py#L20)) `def compress(data)`
- `decompress` (function, [`contrib/legacy/lazyhttpreverseshell.py:23`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazyhttpreverseshell.py#L23)) `def decompress(data)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 42
- Cross-boundary resolved imports (EXTRACTED): 19

## Connections

- [EXTRACTED] depends_on community 7 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/artex.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 7 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/commands/phishing_wizard.py imports modules/phishing_orchestrator.py.

## Risks

- [dataflow UNCHECKED_ALLOC] [`modules/backdoor/server.c:19`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/backdoor/server.c#L19) `main` `sock`: Result of allocator stored in `sock` is never checked against NULL.

## Open Questions

- Why do 4 file(s) lack file-level docs (e.g. [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazygalazy.py))? What purpose do they serve?
- What would break if the most connected file in modules: mcp_server changed?
- Should modules: mcp_server be split, given cohesion 0.70?

## Sources

- [`cli/commands/artex.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/artex.py)
- [`cli/commands/phishing_wizard.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/phishing_wizard.py)
- [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazygalazy.py)
- [`contrib/legacy/lazyhttpreverseshell.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/contrib/legacy/lazyhttpreverseshell.py)
- [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/__init__.py)
- [`modules/asset_graph.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/asset_graph.py)
- [`modules/autonomous_loop.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/autonomous_loop.py)
- [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/backdoor/server.c)
- [`modules/evidence.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/evidence.py)
- [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/finding_lifecycle.py)
- [`modules/intercept.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/intercept.py)
- [`modules/lazyown_bprfuzzer.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/lazyown_bprfuzzer.py)
- [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/llm_pool.py)
- [`modules/security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/security_sanitizers.py)
- [`modules/selfupdate.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/selfupdate.py)
- [`modules/sidequestion.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/sidequestion.py)
- [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/traffic_recorder.py)
- [`pwntomate.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/pwntomate.py)
- [`skills/hermes-lazyown/claudemd_rules.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/hermes-lazyown/claudemd_rules.py)
- [`skills/hermes-lazyown/config_bridge.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/hermes-lazyown/config_bridge.py)
- *... and 10 more*
