# modules: ai_model

*Community 14 | 43 files | cohesion 0.39*

## Definition

This community groups 43 file(s) rooted at `modules` with dominant language py (cohesion 0.39). Central symbols: `AIModel`, `AIResult`, `AffinityRouter`, `AiCommandSet`, `AnthropicModel`, `AssembledPrompt`, `BedrockGatewayError`, `BudgetConfig`. Core file: [`tests/test_llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_llm_orchestrator.py) (89 symbols). Documented purpose: Artificial Intelligence command set.  Covers the ``do_ask``, ``do_groq``, ``do_ai_playbook`` and ``do_ai_toggle`` commands. ``ask`` answers through the configur.

## Files

### `modules` (18 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/ai_fallback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ai_fallback.py) | py | utility | 12 | yes |
| [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ai_model.py) | py | business_logic | 46 | yes |
| [`modules/bedrock_gateway.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bedrock_gateway.py) | py | utility | 11 | yes |
| [`modules/lazyllmchat.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazyllmchat.py) | py | utility | 30 | yes |
| [`modules/llm_client.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_client.py) | py | infrastructure | 14 | yes |

### `tests` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_ai_commands_llm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_ai_commands_llm.py) | py | testing | 18 | yes |
| [`tests/test_autonomous_ops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_autonomous_ops.py) | py | testing | 15 | yes |
| [`tests/test_bedrock_gateway.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_bedrock_gateway.py) | py | testing | 15 | yes |
| [`tests/test_llm_adapter_parity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_llm_adapter_parity.py) | py | testing | 42 | yes |
| [`tests/test_llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_llm_budget.py) | py | testing | 27 | yes |

### `modules/loop` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/configurator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/configurator.py) | py | infrastructure | 4 | yes |
| [`modules/loop/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_pool.py) | py | utility | 32 | yes |
| [`modules/loop/llm_router.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_router.py) | py | presentation | 10 | yes |
| [`modules/loop/llm_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_scheduler.py) | py | infrastructure | 11 | yes |

### `contrib/legacy` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`contrib/legacy/lazyaddon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py) | py | utility | 14 | yes |
| [`contrib/legacy/lazyllmchat.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyllmchat.py) | py | utility | 30 | no |

### `core` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py) | py | utility | 45 | yes |
| [`core/llm_key_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py) | py | utility | 17 | yes |

### `cli/commands` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/ai.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py) | py | utility | 9 | yes |

### `skills/mcp_tools` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/get_llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/get_llm_budget.py) | py | utility | 1 | yes |

*... and 23 more files in this community.*


## Key Symbols

- `AiCommandSet` (class, [`cli/commands/ai.py:74`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py#L74)) `class AiCommandSet(LazyOwnCommandSet)` - Pending phase module for the Artificial Intelligence commands.
- `do_bedrock_gateway` (method, [`cli/commands/ai.py:81`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py#L81)) `def do_bedrock_gateway(self, line)` - Inspect the Bedrock gateway configuration.
- `do_ask` (method, [`cli/commands/ai.py:120`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py#L120)) `def do_ask(self, line)` - Ask the AI a question with current session context pre-loaded.
- `do_groq` (method, [`cli/commands/ai.py:208`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py#L208)) `def do_groq(self, line)` - Generate a single-line command through the Groq backend.
- `do_poolcheck` (method, [`cli/commands/ai.py:239`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py#L239)) `def do_poolcheck(self, line)` - Prove the LLM failover pool order with one live prompt.
- `_serve` (function, [`cli/commands/ai.py:262`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py#L262)) `def _serve(member_id, backend_name, text)`
- `do_ai_playbook` (method, [`cli/commands/ai.py:296`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py#L296)) `def do_ai_playbook(self, line)` - Generate an offensive playbook from Nmap CSV + KB + Ollama.
- `do_ai_toggle` (method, [`cli/commands/ai.py:403`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py#L403)) `def do_ai_toggle(self, _arg)` - Toggle the in-process AI assistant on or off.
- `do_llm_budget` (method, [`cli/commands/ai.py:420`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py#L420)) `def do_llm_budget(self, line)` - Show the LLM daily cost budget, per call token cap, and current spend.
- `parse_github_url` (function, [`contrib/legacy/lazyaddon_creator.py:49`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L49)) `def parse_github_url(url)` - Extrae (owner, repo) de una URL de GitHub.
- `github_api_get` (function, [`contrib/legacy/lazyaddon_creator.py:58`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L58)) `def github_api_get(owner, repo, endpoint)` - GET a la API pública de GitHub (sin auth, rate-limit 60/hr).
- `fetch_repo_metadata` (function, [`contrib/legacy/lazyaddon_creator.py:68`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L68)) `def fetch_repo_metadata(owner, repo)` - Devuelve metadata básica del repo.
- `fetch_readme` (function, [`contrib/legacy/lazyaddon_creator.py:73`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L73)) `def fetch_readme(owner, repo)` - Descarga y decodifica el README.
- `fetch_root_files` (function, [`contrib/legacy/lazyaddon_creator.py:85`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L85)) `def fetch_root_files(owner, repo)` - Lista nombres de archivos en el directorio raíz.
- `build_llm_prompt` (function, [`contrib/legacy/lazyaddon_creator.py:98`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L98)) `def build_llm_prompt(meta, readme, root_files)` - Construye el prompt para el LLM.
- `extract_json_from_response` (function, [`contrib/legacy/lazyaddon_creator.py:164`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L164)) `def extract_json_from_response(text)` - Extrae el primer bloque JSON de una respuesta de LLM.
- `heuristic_install_command` (function, [`contrib/legacy/lazyaddon_creator.py:192`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L192)) `def heuristic_install_command(root_files, language)` - Infiere un install_command básico a partir de los archivos raíz.
- `heuristic_execute_command` (function, [`contrib/legacy/lazyaddon_creator.py:211`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L211)) `def heuristic_execute_command(name, root_files, language)` - Infiere un execute_command básico.
- `heuristic_params` (function, [`contrib/legacy/lazyaddon_creator.py:245`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L245)) `def heuristic_params(name, readme, root_files)` - Infiere parámetros comunes basándose en el nombre y README.
- `fallback_yaml_data` (function, [`contrib/legacy/lazyaddon_creator.py:276`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L276)) `def fallback_yaml_data(meta, readme, root_files)` - Genera datos de addon usando solo heurísticas locales (sin LLM).
- `build_yaml` (function, [`contrib/legacy/lazyaddon_creator.py:300`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L300)) `def build_yaml(data, repo_url)` - Construye la estructura de dict que representa el addon YAML.
- `save_yaml` (function, [`contrib/legacy/lazyaddon_creator.py:336`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L336)) `def save_yaml(addon, output_dir)` - Guarda el dict como archivo YAML en output_dir.
- `main` (function, [`contrib/legacy/lazyaddon_creator.py:357`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py#L357)) `def main()`
- `LazyOwnShellBridge` (class, [`contrib/legacy/lazyllmchat.py:22`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyllmchat.py#L22)) `class LazyOwnShellBridge`
- `__init__` (method, [`contrib/legacy/lazyllmchat.py:25`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyllmchat.py#L25)) `def __init__(self, script_path)`
- `_load_shell` (method, [`contrib/legacy/lazyllmchat.py:31`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyllmchat.py#L31)) `def _load_shell(self)`
- `no_history_init` (function, [`contrib/legacy/lazyllmchat.py:38`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyllmchat.py#L38)) `def no_history_init(self_)`
- `execute` (method, [`contrib/legacy/lazyllmchat.py:65`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyllmchat.py#L65)) `def execute(self, command)`
- `target` (function, [`contrib/legacy/lazyllmchat.py:70`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyllmchat.py#L70)) `def target()`
- `SessionContextProvider` (class, [`contrib/legacy/lazyllmchat.py:104`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyllmchat.py#L104)) `class SessionContextProvider`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 136
- Cross-boundary resolved imports (EXTRACTED): 151

## Connections

- [EXTRACTED] depends_on community 14 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/commands/ai.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 14 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/ai.py imports modules/llm_adapter.py.
- [EXTRACTED] depends_on community 14 <-> 6 (strength 0.9): Extracted import edge crosses communities: cli/commands/ai.py imports modules/llm_yaml_repair.py.

## Risks

- [cycle] [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py) -> [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py) -> [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_tasks.py) -> [`modules/loop/goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/goal_agent.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py) -> [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_verdict.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mediation/hub.py) -> [`modules/mediation/telemetry_mediator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mediation/telemetry_mediator.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_ai_bridge.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp.py) -> [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mcp_agent_bridge.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)
- [cycle] [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py) -> [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ai_model.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py)
- [cycle] [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py) -> [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ai_model.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py)
- [cycle] [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py) -> [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ai_model.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py)
- [cycle] [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_orchestrator.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py)
- [cycle] [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_orchestrator.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py)
- [layer strict] [`tests/test_vulnbot_fallback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_vulnbot_fallback.py) (testing) -> [`modules/vulnbot.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/vulnbot.py) (presentation)

## Open Questions

- Why do 1 file(s) lack file-level docs (e.g. [`contrib/legacy/lazyllmchat.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyllmchat.py))? What purpose do they serve?
- Can the cycle [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py) -> [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py) -> [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_tasks.py) -> [`modules/loop/goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/goal_agent.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py) -> [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_verdict.py) -> [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py) -> [`modules/lazy_orchestrator_feedback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_orchestrator_feedback.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_intel.py) -> [`modules/mediation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mediation/__init__.py) -> [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mediation/contracts.py) -> [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mediation/hub.py) -> [`modules/mediation/telemetry_mediator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mediation/telemetry_mediator.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_ai_bridge.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp.py) -> [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mcp_agent_bridge.py) -> [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py) -> [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_orchestrator.py) -> [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_engine.py) be broken with an interface?
- What would break if the most connected file in modules: ai_model changed?
- Should modules: ai_model be split, given cohesion 0.39?

## Sources

- [`cli/commands/ai.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/ai.py)
- [`contrib/legacy/lazyaddon_creator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyaddon_creator.py)
- [`contrib/legacy/lazyllmchat.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/contrib/legacy/lazyllmchat.py)
- [`core/llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py)
- [`core/llm_key_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py)
- [`modules/ai_fallback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ai_fallback.py)
- [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ai_model.py)
- [`modules/bedrock_gateway.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/bedrock_gateway.py)
- [`modules/lazyllmchat.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazyllmchat.py)
- [`modules/llm_client.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_client.py)
- [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py)
- [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_orchestrator.py)
- [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_pool.py)
- [`modules/llm_prompts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_prompts.py)
- [`modules/llm_timeouts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_timeouts.py)
- [`modules/local_llm_profile.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/local_llm_profile.py)
- [`modules/loop/configurator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/configurator.py)
- [`modules/loop/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_pool.py)
- [`modules/loop/llm_router.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_router.py)
- [`modules/loop/llm_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_scheduler.py)
- *... and 23 more*
