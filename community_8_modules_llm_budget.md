# modules: llm_budget

*Community 8 | 40 files | cohesion 0.47*

## Definition

This community groups 40 file(s) rooted at `modules` with dominant language py (cohesion 0.47). Central symbols: `AIModel`, `AIResult`, `ASTToolExtractor`, `AgentRunner`, `AgentTool`, `AnthropicModel`, `BridgeCatalog`, `BudgetConfig`. Core file: [`tests/test_llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_llm_orchestrator.py) (89 symbols). Documented purpose: Unified Ollama/DeepSeek client for LazyOwn — merges lazydeepseekcli_local + lazydeepseekcli_localreport.  Provides streaming SSE responses via Flask for both re.

## Files

### `modules` (16 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/agent_runner.py) | py | utility | 39 | yes |
| [`modules/ai_fallback.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ai_fallback.py) | py | utility | 12 | yes |
| [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ai_model.py) | py | business_logic | 44 | yes |
| [`modules/colors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/colors.py) | py | utility | 3 | no |

### `contrib/legacy` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazydeepseekcli.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py) | py | presentation | 16 | yes |
| [`contrib/legacy/lazygptcli.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py) | py | utility | 14 | yes |
| [`contrib/legacy/lazygptcli_unified.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli_unified.py) | py | utility | 29 | yes |

### `modules/c2_channels` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/c2_channels/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/c2_channels/__init__.py) | py | utility | 0 | yes |
| [`modules/c2_channels/base.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/c2_channels/base.py) | py | utility | 9 | yes |
| [`modules/c2_channels/discord.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/c2_channels/discord.py) | py | utility | 6 | yes |

### `.` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`discord_c2.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/discord_c2.py) | py | utility | 21 | no |
| [`slack_c2_bot.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/slack_c2_bot.py) | py | utility | 16 | yes |
| [`telegram_c2.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/telegram_c2.py) | py | utility | 19 | no |

### `core` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/llm_budget.py) | py | utility | 45 | yes |
| [`core/llm_key_pool.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/llm_key_pool.py) | py | utility | 17 | yes |
| [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/parsers.py) | py | utility | 1 | yes |

### `tests` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/_c2_channel_fakes.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/_c2_channel_fakes.py) | py | testing | 23 | yes |
| [`tests/test_llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_llm_budget.py) | py | testing | 27 | yes |
| [`tests/test_llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_llm_orchestrator.py) | py | testing | 89 | yes |

### `skills/mcp_tools` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/get_llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/get_llm_budget.py) | py | utility | 1 | yes |

*... and 20 more files in this community.*


## Key Symbols

- `truncate_message` (function, [`contrib/legacy/lazydeepseekcli.py:41`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L41)) `def truncate_message(message, max_chars)`
- `configure_logging` (function, [`contrib/legacy/lazydeepseekcli.py:45`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L45)) `def configure_logging(debug)`
- `_load_payload_kv` (function, [`contrib/legacy/lazydeepseekcli.py:50`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L50)) `def _load_payload_kv()`
- `_load_report_context` (function, [`contrib/legacy/lazydeepseekcli.py:68`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L68)) `def _load_report_context()`
- `_prompt_redteam` (function, [`contrib/legacy/lazydeepseekcli.py:79`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L79)) `def _prompt_redteam(base_prompt, history, knowledge_base)`
- `_prompt_report` (function, [`contrib/legacy/lazydeepseekcli.py:118`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L118)) `def _prompt_report(base_prompt, history, knowledge_base)`
- `load_knowledge_base` (function, [`contrib/legacy/lazydeepseekcli.py:167`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L167)) `def load_knowledge_base(file_path)`
- `save_knowledge_base` (function, [`contrib/legacy/lazydeepseekcli.py:174`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L174)) `def save_knowledge_base(knowledge_base, file_path)`
- `add_to_knowledge_base` (function, [`contrib/legacy/lazydeepseekcli.py:179`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L179)) `def add_to_knowledge_base(prompt, command, file_path)`
- `get_relevant_knowledge` (function, [`contrib/legacy/lazydeepseekcli.py:185`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L185)) `def get_relevant_knowledge(prompt)`
- `transform_knowledge_base` (function, [`contrib/legacy/lazydeepseekcli.py:193`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L193)) `def transform_knowledge_base(prompt_builder)`
- `_ollama_stream` (function, [`contrib/legacy/lazydeepseekcli.py:224`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L224)) `def _ollama_stream(prompt_text, mode, timeout)`
- `generate` (function, [`contrib/legacy/lazydeepseekcli.py:233`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L233)) `def generate()`
- `process_prompt_local` (function, [`contrib/legacy/lazydeepseekcli.py:262`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L262)) `def process_prompt_local(prompt, debug, mode)`
- `process_prompt_localreport` (function, [`contrib/legacy/lazydeepseekcli.py:270`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L270)) `def process_prompt_localreport(prompt, debug, mode)`
- `parse_args` (function, [`contrib/legacy/lazydeepseekcli.py:278`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py#L278)) `def parse_args()`
- `signal_handler` (function, [`contrib/legacy/lazygptcli.py:66`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L66)) `def signal_handler(sig, frame)`
- `show_help` (function, [`contrib/legacy/lazygptcli.py:73`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L73)) `def show_help(message)`
- `check_api_key` (function, [`contrib/legacy/lazygptcli.py:77`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L77)) `def check_api_key()`
- `configure_logging` (function, [`contrib/legacy/lazygptcli.py:83`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L83)) `def configure_logging(debug)`
- `parse_args` (function, [`contrib/legacy/lazygptcli.py:87`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L87)) `def parse_args()`
- `create_complex_prompt` (function, [`contrib/legacy/lazygptcli.py:94`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L94)) `def create_complex_prompt(base_prompt, history, knowledge_base, error_message)`
- `execute_command` (function, [`contrib/legacy/lazygptcli.py:108`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L108)) `def execute_command(command)`
- `load_knowledge_base` (function, [`contrib/legacy/lazygptcli.py:118`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L118)) `def load_knowledge_base(file_path)`
- `save_knowledge_base` (function, [`contrib/legacy/lazygptcli.py:124`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L124)) `def save_knowledge_base(knowledge_base, file_path)`
- `add_to_knowledge_base` (function, [`contrib/legacy/lazygptcli.py:128`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L128)) `def add_to_knowledge_base(prompt, command, file_path)`
- `get_relevant_knowledge` (function, [`contrib/legacy/lazygptcli.py:133`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L133)) `def get_relevant_knowledge(prompt)`
- `transform_knowledge_base` (function, [`contrib/legacy/lazygptcli.py:141`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L141)) `def transform_knowledge_base(client)`
- `cleanup_temp_files` (function, [`contrib/legacy/lazygptcli.py:164`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L164)) `def cleanup_temp_files()`
- `main` (function, [`contrib/legacy/lazygptcli.py:177`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py#L177)) `def main()`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 110
- Cross-boundary resolved imports (EXTRACTED): 89

## Connections

- [EXTRACTED] depends_on community 2 <-> 8 (strength 0.9): Extracted import edge crosses communities: cli/banner_config.py imports core/parsers.py.
- [EXTRACTED] depends_on community 3 <-> 8 (strength 0.9): Extracted import edge crosses communities: cli/commands/ai.py imports modules/llm_adapter.py.

## Risks

- [taint high] [`cli/banner_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/banner_config.py) -> [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/parsers.py) via `subprocess` (1 hops)
- [cycle] [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py) -> [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py) -> [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/beacon_loop.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_orchestrator.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)
- [cycle] [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py) -> [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py) -> [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/beacon_loop.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py) -> [`modules/harness.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/harness.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)
- [cycle] [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py) -> [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/beacon_loop.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py)
- [cycle] [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py) -> [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ai_model.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py)
- [cycle] [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py) -> [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ai_model.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py)
- [cycle] [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py) -> [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ai_model.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py)
- [cycle] [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_orchestrator.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py)
- [cycle] [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_orchestrator.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py)
- [layer strict] [`tests/test_c2_surfaces.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_c2_surfaces.py) (testing) -> [`contrib/legacy/lazydeepseekcli.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py) (presentation)
- [dataflow UNCHECKED_ALLOC] [`contrib/legacy/lazyproxy.py:153`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyproxy.py#L153) `handle_request` `server_socket`: Result of allocator stored in `server_socket` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`contrib/legacy/lazyproxy.py:184`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyproxy.py#L184) `start_proxy` `proxy_socket`: Result of allocator stored in `proxy_socket` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`contrib/legacy/lazyseo.py:50`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyseo.py#L50) `results` `content`: Result of allocator stored in `content` is never checked against NULL.

## Open Questions

- Why do 6 file(s) lack file-level docs (e.g. [`contrib/legacy/lazyllmchat.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyllmchat.py))? What purpose do they serve?
- Can the cycle [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py) -> [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py) -> [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/beacon_loop.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_orchestrator.py) be broken with an interface?
- What would break if the most connected file in modules: llm_budget changed?
- Should modules: llm_budget be split, given cohesion 0.47?

## Sources

- [`contrib/legacy/lazydeepseekcli.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazydeepseekcli.py)
- [`contrib/legacy/lazygptcli.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli.py)
- [`contrib/legacy/lazygptcli_unified.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygptcli_unified.py)
- [`contrib/legacy/lazyllmchat.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyllmchat.py)
- [`contrib/legacy/lazyphishingai.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyphishingai.py)
- [`contrib/legacy/lazyproxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyproxy.py)
- [`contrib/legacy/lazyseo.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyseo.py)
- [`core/llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/llm_budget.py)
- [`core/llm_key_pool.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/llm_key_pool.py)
- [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/parsers.py)
- [`core/protocols.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/protocols.py)
- [`discord_c2.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/discord_c2.py)
- [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/agent_runner.py)
- [`modules/ai_fallback.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ai_fallback.py)
- [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ai_model.py)
- [`modules/c2_channels/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/c2_channels/__init__.py)
- [`modules/c2_channels/base.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/c2_channels/base.py)
- [`modules/c2_channels/discord.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/c2_channels/discord.py)
- [`modules/c2_channels/slack.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/c2_channels/slack.py)
- [`modules/c2_channels/telegram.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/c2_channels/telegram.py)
- *... and 20 more*
