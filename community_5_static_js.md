# static/js

*Community 5 | 56 files | cohesion 0.48*

## Definition

This community groups 56 file(s) rooted at `static/js` with dominant language py (cohesion 0.48). Central symbols: `A`, `AiCommandSet`, `As`, `AuthError`, `B`, `BUFFER`, `BackgroundSize`, `Be`. Core file: [`static/js/html2pdf.bundle.min.js`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/static/js/html2pdf.bundle.min.js) (738 symbols). Documented purpose: ``assign`` business logic.  Extracted from :class:`LazyOwnShell.do_assign` so the persistence and validation behaviour can be unit-tested without booting the cm.

## Files

### `static/js` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`static/js/3d-force-graph-1.73.4.min.js`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/static/js/3d-force-graph-1.73.4.min.js) | js | utility | 176 | yes |
| [`static/js/bootstrap-4.5.2.min.js`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/static/js/bootstrap-4.5.2.min.js) | js | infrastructure | 7 | yes |
| [`static/js/bootstrap-5.3.0.bundle.min.js`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/static/js/bootstrap-5.3.0.bundle.min.js) | js | infrastructure | 28 | yes |

### `core` (10 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/__init__.py) | py | utility | 0 | yes |
| [`core/dependencies.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/dependencies.py) | py | utility | 23 | yes |
| [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/errors.py) | py | utility | 23 | yes |

### `tests` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_ai_commands_llm.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/tests/test_ai_commands_llm.py) | py | testing | 18 | yes |
| [`tests/test_core_config.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/tests/test_core_config.py) | py | testing | 19 | yes |
| [`tests/test_dependencies.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/tests/test_dependencies.py) | py | testing | 35 | yes |

### `contrib/legacy` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazybinenc.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazybinenc.py) | py | utility | 2 | no |
| [`contrib/legacy/lazygptcli.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py) | py | utility | 14 | yes |

### `modules` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/colors.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/modules/colors.py) | py | utility | 3 | no |
| [`modules/exp.c`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/modules/exp.c) | c | utility | 58 | yes |

### `.` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`discord_c2.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/discord_c2.py) | py | utility | 21 | no |
| [`key.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/key.py) | py | utility | 1 | no |

### `cli` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/assign.py) | py | utility | 1 | yes |
| [`cli/show.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/show.py) | py | utility | 1 | yes |

### `cli/commands` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/ai.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/commands/ai.py) | py | utility | 8 | yes |

### `lazyc2` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/state.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/lazyc2/state.py) | py | utility | 0 | yes |

### `lazyown-docker` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyown-docker/init.sh`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/lazyown-docker/init.sh) | sh | utility | 0 | no |

*... and 36 more files in this community.*


## Key Symbols

- `apply_assign` (function, [`cli/assign.py:36`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/assign.py#L36)) `def apply_assign(params, key, value)` - Validate, mutate and persist a single payload assignment.
- `AiCommandSet` (class, [`cli/commands/ai.py:71`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/commands/ai.py#L71)) `class AiCommandSet(LazyOwnCommandSet)` - Pending phase module for the Artificial Intelligence commands.
- `do_ask` (method, [`cli/commands/ai.py:78`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/commands/ai.py#L78)) `def do_ask(self, line)` - Ask the AI a question with current session context pre-loaded.
- `do_groq` (method, [`cli/commands/ai.py:166`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/commands/ai.py#L166)) `def do_groq(self, line)` - Generate a single-line command through the Groq backend.
- `do_poolcheck` (method, [`cli/commands/ai.py:197`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/commands/ai.py#L197)) `def do_poolcheck(self, line)` - Prove the LLM failover pool order with one live prompt.
- `_serve` (function, [`cli/commands/ai.py:220`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/commands/ai.py#L220)) `def _serve(member_id, backend_name, text)`
- `do_ai_playbook` (method, [`cli/commands/ai.py:254`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/commands/ai.py#L254)) `def do_ai_playbook(self, line)` - Generate an offensive playbook from Nmap CSV + KB + Ollama.
- `do_ai_toggle` (method, [`cli/commands/ai.py:361`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/commands/ai.py#L361)) `def do_ai_toggle(self, _arg)` - Toggle the in-process AI assistant on or off.
- `do_llm_budget` (method, [`cli/commands/ai.py:378`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/commands/ai.py#L378)) `def do_llm_budget(self, line)` - Show the LLM daily cost budget, per call token cap, and current spend.
- `format_payload` (function, [`cli/show.py:14`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/show.py#L14)) `def format_payload(params)` - Render ``params`` as a sorted, aligned ``key = value`` block.
- `style` (function, [`cli/style.py:49`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/style.py#L49)) `def style(token, theme)` - Return the Rich style string for a semantic token.
- `active_tokens` (function, [`cli/style.py:68`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/style.py#L68)) `def active_tokens(payload)` - Resolve every :data:`TOKEN_KEYS` entry for the payload's theme.
- `paint` (function, [`cli/style.py:84`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/style.py#L84)) `def paint(text, token, payload)` - Render ``text`` with the style of ``token`` for the active theme.
- `render_prompt` (function, [`cli/style.py:98`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/style.py#L98)) `def render_prompt(console, segments, payload)` - Print a themed prompt line composed of ``(text, token)`` pairs.
- `generate_key_iv` (function, [`contrib/legacy/lazybinenc.py:12`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazybinenc.py#L12)) `def generate_key_iv(sessions_path)`
- `main` (function, [`contrib/legacy/lazybinenc.py:54`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazybinenc.py#L54)) `def main()`
- `signal_handler` (function, [`contrib/legacy/lazygptcli.py:66`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L66)) `def signal_handler(sig, frame)`
- `show_help` (function, [`contrib/legacy/lazygptcli.py:73`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L73)) `def show_help(message)`
- `check_api_key` (function, [`contrib/legacy/lazygptcli.py:77`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L77)) `def check_api_key()`
- `configure_logging` (function, [`contrib/legacy/lazygptcli.py:83`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L83)) `def configure_logging(debug)`
- `parse_args` (function, [`contrib/legacy/lazygptcli.py:87`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L87)) `def parse_args()`
- `create_complex_prompt` (function, [`contrib/legacy/lazygptcli.py:94`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L94)) `def create_complex_prompt(base_prompt, history, knowledge_base, error_message)`
- `execute_command` (function, [`contrib/legacy/lazygptcli.py:108`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L108)) `def execute_command(command)`
- `load_knowledge_base` (function, [`contrib/legacy/lazygptcli.py:118`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L118)) `def load_knowledge_base(file_path)`
- `save_knowledge_base` (function, [`contrib/legacy/lazygptcli.py:124`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L124)) `def save_knowledge_base(knowledge_base, file_path)`
- `add_to_knowledge_base` (function, [`contrib/legacy/lazygptcli.py:128`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L128)) `def add_to_knowledge_base(prompt, command, file_path)`
- `get_relevant_knowledge` (function, [`contrib/legacy/lazygptcli.py:133`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L133)) `def get_relevant_knowledge(prompt)`
- `transform_knowledge_base` (function, [`contrib/legacy/lazygptcli.py:141`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L141)) `def transform_knowledge_base(client)`
- `cleanup_temp_files` (function, [`contrib/legacy/lazygptcli.py:164`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L164)) `def cleanup_temp_files()`
- `main` (function, [`contrib/legacy/lazygptcli.py:177`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py#L177)) `def main()`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 296
- Cross-boundary resolved imports (EXTRACTED): 121

## Connections

- [EXTRACTED] depends_on community 0 <-> 5 (strength 0.9): Extracted import edge crosses communities: cli/banner_config.py imports core/parsers.py.
- [EXTRACTED] depends_on community 5 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/commands/ai.py imports modules/llm_factory.py.
- [EXTRACTED] depends_on community 5 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/commands/ai.py imports modules/killchain.py.
- [EXTRACTED] depends_on community 7 <-> 5 (strength 0.9): Extracted import edge crosses communities: cli/commands/command_and_control_migrated.py imports cli/assign.py.
- [EXTRACTED] depends_on community 4 <-> 5 (strength 0.9): Extracted import edge crosses communities: cli/commands/defaults.py imports cli/assign.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/banner_config.py) -> [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/parsers.py) via `subprocess` (1 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/banner_config.py) -> [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/payload_schema.py) via `subprocess` (3 hops)
- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/banner_config.py) -> [`core/llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/llm_budget.py) via `subprocess` (5 hops)
- [dataflow UNCHECKED_ALLOC] [`contrib/legacy/lazyproxy.py:153`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazyproxy.py#L153) `handle_request` `server_socket`: Result of allocator stored in `server_socket` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`contrib/legacy/lazyproxy.py:184`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazyproxy.py#L184) `start_proxy` `proxy_socket`: Result of allocator stored in `proxy_socket` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`contrib/legacy/lazyseo.py:50`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazyseo.py#L50) `results` `content`: Result of allocator stored in `content` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`modules/exp.c:218`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/modules/exp.c#L218) `spray_keyring_list_overwrite_purpose` `id_buffer`: Result of allocator stored in `id_buffer` is never checked against NULL.
- [dataflow DEAD_STORE] [`modules/exp.c:274`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/modules/exp.c#L274) `awake_partial_keys` `keylen`: `keylen` assigned at line 274 but never read afterwards.
- [dataflow UNCHECKED_ALLOC] [`modules/exp.c:313`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/modules/exp.c#L313) `unshare_setup` `temp`: Result of allocator stored in `temp` is never checked against NULL.
- [dataflow DEAD_STORE] [`modules/exp.c:340`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/modules/exp.c#L340) `set_stable_table_and_set` `set_id`: `set_id` assigned at line 340 but never read afterwards.
- [dataflow DEAD_STORE] [`modules/exp.c:344`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/modules/exp.c#L344) `set_stable_table_and_set` `exprid`: `exprid` assigned at line 344 but never read afterwards.

## Open Questions

- Why do 14 file(s) lack file-level docs (e.g. [`contrib/legacy/lazybinenc.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazybinenc.py))? What purpose do they serve?
- What would break if the most connected file in static/js changed?
- Should static/js be split, given cohesion 0.48?

## Sources

- [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/assign.py)
- [`cli/commands/ai.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/commands/ai.py)
- [`cli/show.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/show.py)
- [`cli/style.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/cli/style.py)
- [`contrib/legacy/lazybinenc.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazybinenc.py)
- [`contrib/legacy/lazygptcli.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli.py)
- [`contrib/legacy/lazygptcli_unified.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazygptcli_unified.py)
- [`contrib/legacy/lazyphishingai.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazyphishingai.py)
- [`contrib/legacy/lazyproxy.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazyproxy.py)
- [`contrib/legacy/lazyseo.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/contrib/legacy/lazyseo.py)
- [`core/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/__init__.py)
- [`core/dependencies.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/dependencies.py)
- [`core/errors.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/errors.py)
- [`core/http.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/http.py)
- [`core/llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/llm_budget.py)
- [`core/network.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/network.py)
- [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/parsers.py)
- [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/payload_schema.py)
- [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/process.py)
- [`core/prompt.py`](https://github.com/grisuno/LazyOwn/blob/f63de0ac035206419548c09b8863ba5e4dae599c/core/prompt.py)
- *... and 36 more*
