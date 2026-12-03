# API (page 25 of 29)
Previous: [API_p24.md](Agent-API_p24)

## skills/mcp_tools/hive_spawn.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_spawn.py:39`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/hive_spawn.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_spawn MCP tool.

## skills/mcp_tools/hive_status.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_status.py:21`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/hive_status.py#L21) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_status MCP tool.

## skills/mcp_tools/inject_objective.py
Depends on: [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_objective.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/inject_objective.py:52`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/inject_objective.py#L52) `def handle(arguments, tool_name, ctx)` -- Inject one objective into the queue and report the new pending count.

## skills/mcp_tools/inspect_tool_schema.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/inspect_tool_schema.py:30`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/inspect_tool_schema.py#L30) `def handle(arguments, tool_name, ctx)` -- Handle the inspect request.

## skills/mcp_tools/job_status.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/job_status.py:37`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/job_status.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_job_status MCP tool.

## skills/mcp_tools/lazy_addon.py
Depends on: [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_registry.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_addon.py:27`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_addon.py#L27) `def handle(arguments, tool_name, ctx)` -- List addon triggers or return matches for a service as JSON.

## skills/mcp_tools/lazy_board.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_board.py:36`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_board.py#L36) `def handle(arguments, tool_name, ctx)` -- Return one page of the broadcast board as JSON.

## skills/mcp_tools/lazy_compact.py
Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_compact.py:35`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_compact.py#L35) `def handle(arguments, tool_name, ctx)` -- Dispatch the compaction action and return its result as JSON.

## skills/mcp_tools/lazy_delete.py
Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_delete.py:33`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_delete.py#L33) `def handle(arguments, tool_name, ctx)` -- Delete or preview-delete an intent and return the result as JSON.

## skills/mcp_tools/lazy_finding.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
Imported by: [`modules/lazy_mentions.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_mentions.py)
- `handle` (function) [`skills/mcp_tools/lazy_finding.py:34`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_finding.py#L34) `def handle(arguments, tool_name, ctx)` -- Persist a finding node and return its record as JSON.

## skills/mcp_tools/lazy_hint.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_hint.py:26`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_hint.py#L26) `def handle(arguments, tool_name, ctx)` -- Create a hint node and return its record as JSON.

## skills/mcp_tools/lazy_intel.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_exposure.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_intel.py:53`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_intel.py#L53) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_lazy_intel MCP tool.

## skills/mcp_tools/lazy_mention.py
Depends on: [`modules/lazy_mentions.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_mentions.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_mention.py:28`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_mention.py#L28) `def handle(arguments, tool_name, ctx)` -- Return one page of mention items plus the next cursor as JSON.

## skills/mcp_tools/lazy_proxy.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_proxy.py:39`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_proxy.py#L39) `def handle(arguments, tool_name, ctx)` -- Dispatch the proxy action and return its status as JSON.

## skills/mcp_tools/lazy_status.py
Depends on: [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_status.py:19`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_status.py#L19) `def handle(arguments, tool_name, ctx)` -- Return the lazy-bridge status snapshot as JSON.

## skills/mcp_tools/lazy_sync.py
Depends on: [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_sync.py:19`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_sync.py#L19) `def handle(arguments, tool_name, ctx)` -- Run a full lazy-bridge sync and return its result as JSON.

## skills/mcp_tools/lazy_trace.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_trace.py:29`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_trace.py#L29) `def handle(arguments, tool_name, ctx)` -- Return up to the hit cap of matching activity-log entries as JSON.

## skills/mcp_tools/lazy_workspace.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_workspace.py:30`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazy_workspace.py#L30) `def handle(arguments, tool_name, ctx)` -- Dispatch the workspace action and return its result as JSON.

## skills/mcp_tools/lazymode_exec.py
Depends on: [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/sdk/lazymode/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazymode_exec.py:53`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazymode_exec.py#L53) `def handle(arguments, tool_name, ctx)` -- Run the script with the selected backend and return its result.

## skills/mcp_tools/lazymode_playbook.py
Depends on: [`modules/lazymode_playbook.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazymode_playbook.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazymode_playbook.py:53`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazymode_playbook.py#L53) `def handle(arguments, tool_name, ctx)` -- List lazymode playbooks or run one, returning JSON text.

## skills/mcp_tools/lazymode_search.py
Depends on: [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/sdk/lazymode/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazymode_search.py:43`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazymode_search.py#L43) `def handle(arguments, tool_name, ctx)` -- Return SDK surface entries matching the query as JSON text.

## skills/mcp_tools/lazysearch.py
Depends on: [`modules/lazy_search.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_search.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazysearch.py:48`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lazysearch.py#L48) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_lazysearch MCP tool.

## skills/mcp_tools/list_addons.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_addons.py:20`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/list_addons.py#L20) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_addons MCP tool.

## skills/mcp_tools/list_agents.py
Depends on: [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/mcp_agent_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_agents.py:28`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/list_agents.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_agents MCP tool.

## skills/mcp_tools/list_event_rules.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/event_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_event_rules.py:25`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/list_event_rules.py#L25) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_event_rules MCP tool.

## skills/mcp_tools/list_modules.py
Depends on: [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/module_registry.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_modules.py:27`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/list_modules.py#L27) `def handle(arguments, tool_name, ctx)` -- Return discovered modules as JSON, optionally filtered by type.

## skills/mcp_tools/list_params.py
Depends on: [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/param_registry.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_params.py:36`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/list_params.py#L36) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_params MCP tool.

## skills/mcp_tools/list_plugins.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_plugins.py:17`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/list_plugins.py#L17) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_plugins MCP tool.

## skills/mcp_tools/list_sessions.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_sessions.py:26`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/list_sessions.py#L26) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_sessions MCP tool.

## skills/mcp_tools/list_targets.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_targets.py:30`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/list_targets.py#L30) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_targets MCP tool.

## skills/mcp_tools/llm_ask.py
Depends on: [`skills/lazyown_llm.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_llm.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/llm_ask.py:67`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/llm_ask.py#L67) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_llm_ask MCP tool.

## skills/mcp_tools/lolbas_list.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lolbas_list.py:34`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lolbas_list.py#L34) `def handle(arguments, tool_name, ctx)` -- Return LOLBAS techniques discovered in plugin YAML files as JSON.

## skills/mcp_tools/lolbas_use.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lolbas_use.py:44`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/lolbas_use.py#L44) `def handle(arguments, tool_name, ctx)` -- Resolve and run one LOLBAS technique, returning command and output.

## skills/mcp_tools/loop_smoke.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_engine.py), [`modules/loop_limits.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_limits.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/loop_smoke.py:65`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/loop_smoke.py#L65) `def handle(arguments, tool_name, ctx)` -- Run a one-leg loop smoke test and return the goal verdict.

## skills/mcp_tools/manage_permissions.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/manage_permissions.py:56`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/manage_permissions.py#L56) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_manage_permissions MCP tool.

## skills/mcp_tools/memory_recall.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py), [`skills/mcp_tools/memory_store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/memory_store.py)
- `handle` (function) [`skills/mcp_tools/memory_recall.py:43`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/memory_recall.py#L43) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_memory_recall MCP tool.

## skills/mcp_tools/memory_store.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
Imported by: [`skills/mcp_tools/memory_recall.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/memory_recall.py)
- `handle` (function) [`skills/mcp_tools/memory_store.py:32`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/memory_store.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_memory_store MCP tool.

## skills/mcp_tools/metrics_summary.py
Depends on: [`modules/metrics.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/metrics.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/metrics_summary.py:40`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/metrics_summary.py#L40) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_metrics_summary MCP tool.

## skills/mcp_tools/misp_export.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/misp_export.py:38`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/misp_export.py#L38) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_misp_export MCP tool.

## skills/mcp_tools/next_objective.py
Depends on: [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_objective.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/next_objective.py:29`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/next_objective.py#L29) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_next_objective MCP tool.

## skills/mcp_tools/opencode_config.py
Depends on: [`scripts/lazy_opencode_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/scripts/lazy_opencode_config.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/opencode_config.py:38`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/opencode_config.py#L38) `def handle(arguments, tool_name, ctx)` -- Patch opencode/hermes configs to the local llama.cpp server.

## skills/mcp_tools/palette.py
Depends on: [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/palette.py), [`cli/palette_command.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/palette_command.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/palette.py:41`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/palette.py#L41) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_palette MCP tool.

## skills/mcp_tools/parquet_annotate.py
Depends on: [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_parquet_db.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/parquet_annotate.py:51`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/parquet_annotate.py#L51) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_parquet_annotate MCP tool.

## skills/mcp_tools/parquet_query.py
Depends on: [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_parquet_db.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/parquet_query.py:87`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/parquet_query.py#L87) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_parquet_query MCP tool.

## skills/mcp_tools/phase_guide.py
Depends on: [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazyown_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/phase_guide.py:64`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/phase_guide.py#L64) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_phase_guide MCP tool.

## skills/mcp_tools/pipeline_list.py
Depends on: [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/pipeline_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pipeline_list.py:18`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/pipeline_list.py#L18) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_pipeline_list MCP tool.

## skills/mcp_tools/pipeline_run.py
Depends on: [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/pipeline_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pipeline_run.py:46`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/pipeline_run.py#L46) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_pipeline_run MCP tool.

## skills/mcp_tools/pipeline_status.py
Depends on: [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/pipeline_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pipeline_status.py:28`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/pipeline_status.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_pipeline_status MCP tool.

## skills/mcp_tools/pipeline_validate.py
Depends on: [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/pipeline_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pipeline_validate.py:28`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/pipeline_validate.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_pipeline_validate MCP tool.

## skills/mcp_tools/pivot_status.py
Depends on: [`modules/auto_pivot.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_pivot.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pivot_status.py:27`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/pivot_status.py#L27) `def handle(arguments, tool_name, ctx)` -- Return active routes, proxychains config and next-pivot suggestion.

## skills/mcp_tools/playbook_generate.py
Depends on: [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/playbook_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/playbook_generate.py:52`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/playbook_generate.py#L52) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_playbook_generate MCP tool.

## skills/mcp_tools/playbook_run.py
Depends on: [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/playbook_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/playbook_run.py:55`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/playbook_run.py#L55) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_playbook_run MCP tool.

## skills/mcp_tools/policy_status.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/policy_status.py:33`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/policy_status.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_policy_status MCP tool.

## skills/mcp_tools/poll_events.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/event_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/poll_events.py:39`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/poll_events.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_poll_events MCP tool.

## skills/mcp_tools/search_tools.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/search_tools.py:37`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/search_tools.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_search_tools MCP tool.

## skills/mcp_tools/searchsploit.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/searchsploit.py:79`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/searchsploit.py#L79) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_searchsploit MCP tool.

## skills/mcp_tools/session_diff.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_diff.py:32`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/session_diff.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_diff MCP tool.

## skills/mcp_tools/session_init.py
Depends on: [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/killchain.py), [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazyown_bridge.py), [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_init.py:59`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/session_init.py#L59) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_init MCP tool.

## skills/mcp_tools/session_resume.py
Depends on: [`skills/lazyown_session.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_resume.py:37`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/session_resume.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_resume MCP tool.

## skills/mcp_tools/session_state.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_state.py:33`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/session_state.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_state MCP tool.

## skills/mcp_tools/session_status.py
Depends on: [`modules/session_reader.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/session_reader.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_status.py:43`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/session_status.py#L43) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_status MCP tool.

## skills/mcp_tools/set_active_target.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/set_active_target.py:35`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/set_active_target.py#L35) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_set_active_target MCP tool.

## skills/mcp_tools/set_config.py
Depends on: [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/payload_schema.py), [`sdk/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/sdk/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/set_config.py:37`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/set_config.py#L37) `def handle(arguments, tool_name, ctx)` -- Coerce, validate and persist one payload key via the SDK facade.

## skills/mcp_tools/soul.py
Depends on: [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_objective.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/soul.py:42`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/soul.py#L42) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_soul MCP tool.

## skills/mcp_tools/stealth.py
Depends on: [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/autonomous_exploit_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/stealth.py:35`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/stealth.py#L35) `def handle(arguments, tool_name, ctx)` -- Set the stealth level on the exploit engine and persist it to config.

## skills/mcp_tools/subagent_run.py
Depends on: [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/mcp_agent_bridge.py), [`skills/lazyown_session.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/subagent_run.py:45`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/subagent_run.py#L45) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_subagent_run MCP tool.

## skills/mcp_tools/swan_ensemble.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py)
- `handle` (function) [`skills/mcp_tools/swan_ensemble.py:48`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/swan_ensemble.py#L48) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_swan_ensemble MCP tool.

## skills/mcp_tools/swan_route.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py)
- `handle` (function) [`skills/mcp_tools/swan_route.py:37`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/swan_route.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_swan_route MCP tool.

## skills/mcp_tools/swan_run.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py)
- `handle` (function) [`skills/mcp_tools/swan_run.py:45`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/swan_run.py#L45) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_swan_run MCP tool.

## skills/mcp_tools/swan_status.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py)
- `handle` (function) [`skills/mcp_tools/swan_status.py:23`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/swan_status.py#L23) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_swan_status MCP tool.

## skills/mcp_tools/target_context.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/target_context.py:37`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/target_context.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_target_context MCP tool.

## skills/mcp_tools/tasks_cleanup.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/tasks_cleanup.py:37`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/tasks_cleanup.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_tasks_cleanup MCP tool.

## skills/mcp_tools/threat_model.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/threat_model.py:44`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/threat_model.py#L44) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_threat_model MCP tool.

## skills/mcp_tools/timeline.py
Depends on: [`modules/timeline_narrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/timeline_narrator.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/timeline.py:34`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/timeline.py#L34) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_timeline MCP tool.

## skills/mcp_tools/ttp_chain.py
Depends on: [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_resolver.py), [`modules/ttpscope_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ttpscope_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/ttp_chain.py:47`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/ttp_chain.py#L47) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_ttp_chain MCP tool.

## skills/mcp_tools/unified_dashboard.py
Depends on: [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/unified_dashboard.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/unified_dashboard.py:34`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/unified_dashboard.py#L34) `def handle(arguments, tool_name, ctx)` -- Render the unified dashboard as text, or JSON when requested.

## skills/mcp_tools/winbox_eventlogs.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_eventlogs.py:36`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_eventlogs.py#L36) `def handle(arguments, tool_name, ctx)` -- Query Windows event logs inside the WinBox guest.

## skills/mcp_tools/winbox_exec.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_exec.py:38`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_exec.py#L38) `def handle(arguments, tool_name, ctx)` -- Execute a command inside the WinBox guest as SYSTEM or a local user.

## skills/mcp_tools/winbox_gym_list.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_gym_list.py:21`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_gym_list.py#L21) `def handle(arguments, tool_name, ctx)` -- List WinBox gym vectors and validate the index/exploit/chain matrix.

## skills/mcp_tools/winbox_gym_plan.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_gym_plan.py:32`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_gym_plan.py#L32) `def handle(arguments, tool_name, ctx)` -- Build the ordered WinBox gym attack plan for a target.

## skills/mcp_tools/winbox_gym_run.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_gym_run.py:33`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_gym_run.py#L33) `def handle(arguments, tool_name, ctx)` -- Run the WinBox gym matrix against the lab VM and verify captures.

## skills/mcp_tools/winbox_snapshot.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_snapshot.py:29`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_snapshot.py#L29) `def handle(arguments, tool_name, ctx)` -- Manage WinBox snapshots: list, create or restore a rollback point.

## skills/mcp_tools/winbox_status.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_status.py:22`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_status.py#L22) `def handle(arguments, tool_name, ctx)` -- Report WinBox lab readiness, VM state and autonomous-loop attackability.

## skills/mcp_tools/winbox_tools.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_tools.py:29`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_tools.py#L29) `def handle(arguments, tool_name, ctx)` -- Manage tools staged into the WinBox guest (list, add, remove).

## skills/mcp_tools/winbox_vm.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_vm.py:36`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/winbox_vm.py#L36) `def handle(arguments, tool_name, ctx)` -- Drive WinBox VM lifecycle: bootstrap, up, down, suspend, status.

## skills/sessions_watcher.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/event_engine.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/logging_config.py), [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_facts.py), [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_objective.py)
Imported by: [`skills/lazyown_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_daemon.py)
- `_Handler.on_created` (method) [`skills/sessions_watcher.py:376`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/sessions_watcher.py#L376) `def on_created(self, event)`
- `_Handler.on_modified` (method) [`skills/sessions_watcher.py:380`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/sessions_watcher.py#L380) `def on_modified(self, event)`
- `main` (function) [`skills/sessions_watcher.py:430`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/sessions_watcher.py#L430) `def main()`

## skills/setup.sh
- `info` (function) [`skills/setup.sh:15`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/setup.sh#L15)
- `warn` (function) [`skills/setup.sh:16`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/setup.sh#L16)
- `die` (function) [`skills/setup.sh:17`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/setup.sh#L17)
- `paths_for_sudo` (function) [`skills/setup.sh:61`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/setup.sh#L61) -- Collect paths that exist on this system
- `add_nopasswd` (function) [`skills/setup.sh:92`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/setup.sh#L92)

## skills/swan_agent.py
Depends on: [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/detection_oracle.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/logging_config.py), [`modules/moe_router.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/moe_router.py), [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/hive_mind.py), [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_groq_agents.py), [`skills/lazyown_policy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py)
Imported by: [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/daemon_selectors.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_ai_bridge.py), [`skills/mcp_tools/swan_ensemble.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/swan_ensemble.py), [`skills/mcp_tools/swan_route.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/swan_route.py), [`skills/mcp_tools/swan_run.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/swan_run.py), [`skills/mcp_tools/swan_status.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/swan_status.py), [`skills/unified_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py), [`tests/test_moe_rl_swan.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_moe_rl_swan.py)
- `SwanResult.is_success` (method) [`skills/swan_agent.py:167`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L167) `def is_success(self)`
- `IResultAggregator.aggregate` (method) [`skills/swan_agent.py:209`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L209) `def aggregate(self, task_type, goal, votes)` -- Return (synthesis_text, consensus_confidence).
- `ISwanOrchestrator.run` (method) [`skills/swan_agent.py:226`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L226) `def run(self, task_type, goal, engagement_phase, timeout)` -- Execute with the best single expert and return result.
- `ISwanOrchestrator.ensemble_run` (method) [`skills/swan_agent.py:236`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L236) `def ensemble_run(self, task_type, goal, n_experts, engagement_phase, timeout)` -- Execute with top-N experts in parallel and synthesize results.
- `WeightedTextAggregator.aggregate` (method) [`skills/swan_agent.py:264`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L264) `def aggregate(self, task_type, goal, votes)`
- `ExpertExecutor.execute` (method) [`skills/swan_agent.py:351`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L351) `def execute(self, expert_id, backend, model, goal, task_type, timeout, api_key)` -- Run the expert and return a SwanResult.
- `OutcomeEvaluator.evaluate` (method) [`skills/swan_agent.py:479`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L479) `def evaluate(self, result, task_type)` -- Return (reward, detection_prob).
- `SwanOrchestrator.__init__` (method) [`skills/swan_agent.py:572`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L572) `def __init__(self, executor, evaluator, aggregator, api_key)`
- `SwanOrchestrator.run` (method) [`skills/swan_agent.py:592`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L592) `def run(self, task_type, goal, engagement_phase, timeout)` -- Execute the task with the best single expert selected by the MoE+RL router.
- `SwanOrchestrator.ensemble_run` (method) [`skills/swan_agent.py:680`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L680) `def ensemble_run(self, task_type, goal, n_experts, engagement_phase, timeout)` -- Execute with top-N experts in parallel and synthesize results.
- `SwanOrchestrator.status` (method) [`skills/swan_agent.py:763`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L763) `def status(self)` -- Return a diagnostic snapshot of the SWAN system.
- `mcp_swan_run` (function) [`skills/swan_agent.py:945`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L945) `def mcp_swan_run(task_type, goal, phase)` -- Route and execute a task with the best MoE+RL-selected expert.
- `mcp_swan_ensemble` (function) [`skills/swan_agent.py:968`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L968) `def mcp_swan_ensemble(task_type, goal, n_experts, phase)` -- Run top-N experts in parallel and return a synthesized result.
- `mcp_swan_status` (function) [`skills/swan_agent.py:996`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L996) `def mcp_swan_status()` -- Return SWAN system status: expert weights, RL epsilon, performance.
- `mcp_swan_route` (function) [`skills/swan_agent.py:1003`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L1003) `def mcp_swan_route(task_type, goal)` -- Show which expert would be selected for a task without executing.
- `get_swan` (function) [`skills/swan_agent.py:1039`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py#L1039) `def get_swan(api_key)` -- Return (or create) the module-level singleton SwanOrchestrator.

## skills/toposwarm_autonomous.py
Depends on: [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/logging_config.py), [`modules/toposwarm_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/toposwarm_bridge.py)
- `PentestState.add_finding` (method) [`skills/toposwarm_autonomous.py:145`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/toposwarm_autonomous.py#L145) `def add_finding(self, phase_name, text)`
- `PentestState.summary` (method) [`skills/toposwarm_autonomous.py:149`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/toposwarm_autonomous.py#L149) `def summary(self)`
- `PentestState.to_dict` (method) [`skills/toposwarm_autonomous.py:160`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/toposwarm_autonomous.py#L160) `def to_dict(self)`
- `AutonomousAgent.__init__` (method) [`skills/toposwarm_autonomous.py:310`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/toposwarm_autonomous.py#L310) `def __init__(self, state, no_model, verbose, effort, max_phases, json_out)`
- `AutonomousAgent.run` (method) [`skills/toposwarm_autonomous.py:432`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/toposwarm_autonomous.py#L432) `def run(self, start_phase)`
- `main` (function) [`skills/toposwarm_autonomous.py:489`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/toposwarm_autonomous.py#L489) `def main(argv)`

## skills/unified_orchestrator.py
Depends on: [`modules/engage_summary.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/engage_summary.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/hive_mind.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py)
Imported by: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`tests/test_improvements_spec.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_improvements_spec.py)
- `OrchestratorConfig.from_payload` (method) [`skills/unified_orchestrator.py:111`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L111) `def from_payload(cls, payload)` -- Return a config with `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/payload.json)` overrides applied.
- `OrchestratorGoal.with_defaults` (method) [`skills/unified_orchestrator.py:156`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L156) `def with_defaults(self, config)` -- Return a copy with empty fields populated from ``config``.
- `OrchestratorResult.to_dict` (method) [`skills/unified_orchestrator.py:197`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L197) `def to_dict(self)` -- Return a JSON-serialisable dictionary of the result.
- `IOrchestratorBackend.available` (method) [`skills/unified_orchestrator.py:215`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L215) `def available(self)` -- Return ``True`` when this backend can satisfy a request.
- `IOrchestratorBackend.run` (method) [`skills/unified_orchestrator.py:219`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L219) `def run(self, goal)` -- Execute ``goal`` and return a normalised :class:`OrchestratorResult`.
- `EventBus.__init__` (method) [`skills/unified_orchestrator.py:233`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L233) `def __init__(self, config, root)` -- Bind the bus to the active config.
- `EventBus.path` (method) [`skills/unified_orchestrator.py:252`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L252) `def path(self)` -- Return the resolved event file path.
- `EventBus.emit` (method) [`skills/unified_orchestrator.py:256`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L256) `def emit(self, event)` -- Append a single sanitised event to the bus.
- `BackendRegistry.__init__` (method) [`skills/unified_orchestrator.py:303`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L303) `def __init__(self, backends)` -- Bind the registry to a fixed-order tuple of backends.
- `BackendRegistry.names` (method) [`skills/unified_orchestrator.py:327`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L327) `def names(self)` -- Return the registered backend names in declaration order.
- `BackendRegistry.get` (method) [`skills/unified_orchestrator.py:331`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L331) `def get(self, name)` -- Return the backend registered as ``name`` or ``None``.
- `BackendRegistry.available` (method) [`skills/unified_orchestrator.py:335`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L335) `def available(self)` -- Return every backend that currently reports availability.
- `RouterPolicy.__init__` (method) [`skills/unified_orchestrator.py:347`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L347) `def __init__(self, config, registry)` -- Bind the policy to config and backend registry.
- `RouterPolicy.choose` (method) [`skills/unified_orchestrator.py:352`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L352) `def choose(self, goal)` -- Return the backend that should execute ``goal``.
- `DaemonBackend.__init__` (method) [`skills/unified_orchestrator.py:413`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L413) `def __init__(self, config, factory, payload)` -- Bind to config, optional engine factory and payload mapping.
- `DaemonBackend.available` (method) [`skills/unified_orchestrator.py:435`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L435) `def available(self)` -- Return ``True`` when the underlying engine can be imported.
- `DaemonBackend.run` (method) [`skills/unified_orchestrator.py:445`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L445) `def run(self, goal)` -- Execute a single-target kill-chain engagement.
- `DaemonBackend.effective_target` (method) [`skills/unified_orchestrator.py:489`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L489) `def effective_target(self, goal)` -- Return the daemon target this backend would use for ``goal``.
- `HiveBackend.__init__` (method) [`skills/unified_orchestrator.py:622`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L622) `def __init__(self, config, factory)` -- Bind to config and an optional queen factory.
- `HiveBackend.available` (method) [`skills/unified_orchestrator.py:631`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L631) `def available(self)` -- Return ``True`` when the hive engine is importable.
- `HiveBackend.run` (method) [`skills/unified_orchestrator.py:641`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L641) `def run(self, goal)` -- Plan, dispatch, collect and synthesise via the hive.
- `SwanBackend.__init__` (method) [`skills/unified_orchestrator.py:723`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L723) `def __init__(self, config, factory)` -- Bind to config and an optional orchestrator factory.
- `SwanBackend.available` (method) [`skills/unified_orchestrator.py:732`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L732) `def available(self)` -- Return ``True`` when the SWAN engine is importable.
- `SwanBackend.run` (method) [`skills/unified_orchestrator.py:742`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L742) `def run(self, goal)` -- Execute a single SWAN task and normalise the result.
- `GoalValidator.__init__` (method) [`skills/unified_orchestrator.py:826`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L826) `def __init__(self, config)` -- Bind the validator to the active configuration.
- `GoalValidator.validate` (method) [`skills/unified_orchestrator.py:830`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L830) `def validate(self, goal, mode, phase, task_type, target, drones, timeout, api_key, metadata)` -- Return a normalised goal or raise :class:`ValueError`.
- `UnifiedOrchestrator.__init__` (method) [`skills/unified_orchestrator.py:886`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L886) `def __init__(self, config, registry, router, validator, bus)` -- Bind the orchestrator to its collaborators.
- `UnifiedOrchestrator.backends` (method) [`skills/unified_orchestrator.py:902`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L902) `def backends(self)` -- Return the registered backend names in declaration order.
- `UnifiedOrchestrator.execute` (method) [`skills/unified_orchestrator.py:906`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L906) `def execute(self, goal, mode, phase, task_type, target, drones, timeout, api_key, metadata)` -- Validate, route, execute and emit one goal end-to-end.
- `build_default_orchestrator` (function) [`skills/unified_orchestrator.py:1007`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/unified_orchestrator.py#L1007) `def build_default_orchestrator(payload, sessions_dir)` -- Wire the canonical three-backend orchestrator.

## skills/update_knowledge.py
Depends on: [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/logging_config.py), [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_parquet_db.py)
- `main` (function) [`skills/update_knowledge.py:40`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/update_knowledge.py#L40) `def main(argv)`

## slack_c2_bot.py
Depends on: [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/parsers.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyown.py), [`modules/llm_adapter.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_adapter.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)
- `SecureSessionManager.__init__` (method) [`slack_c2_bot.py:32`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L32) `def __init__(self)`
- `SecureSessionManager.register_failed_attempt` (method) [`slack_c2_bot.py:37`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L37) `def register_failed_attempt(self, user_id)`
- `SecureSessionManager.check_lockout` (method) [`slack_c2_bot.py:45`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L45) `def check_lockout(self, user_id)`
- `SecureSessionManager.check_rate_limit` (method) [`slack_c2_bot.py:55`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L55) `def check_rate_limit(self, user_id)`
- `SecureSessionManager.create_session` (method) [`slack_c2_bot.py:66`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L66) `def create_session(self, user_id)`
- `SecureSessionManager.validate_session` (method) [`slack_c2_bot.py:74`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L74) `def validate_session(self, user_id)`
- `SecureSessionManager.set_client` (method) [`slack_c2_bot.py:84`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L84) `def set_client(self, user_id, client_id)`
- `SecureSessionManager.get_client` (method) [`slack_c2_bot.py:88`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L88) `def get_client(self, user_id)`
- `capture_shell_output` (function) [`slack_c2_bot.py:98`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L98) `def capture_shell_output(cmd)`
- `handle_message` (function) [`slack_c2_bot.py:116`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L116) `def handle_message(event, say, logger)`
- `cmd_addcli` (function) [`slack_c2_bot.py:180`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L180) `def cmd_addcli(ack, respond, command)`
- `cmd_clients` (function) [`slack_c2_bot.py:198`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L198) `def cmd_clients(ack, respond, command)`
- `cmd_download` (function) [`slack_c2_bot.py:214`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L214) `def cmd_download(ack, respond, command)`
- `handle_file` (function) [`slack_c2_bot.py:245`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L245) `def handle_file(event, say, logger)`
- `mentioned` (function) [`slack_c2_bot.py:257`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/slack_c2_bot.py#L257) `def mentioned(ack, say, event)`

## static/hexabot/hexabot-spinner.js
Depends on: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/assign.py), [`core/prompt.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/prompt.py)
- `rand` (function) [`static/hexabot/hexabot-spinner.js:46`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L46)
- `clamp` (function) [`static/hexabot/hexabot-spinner.js:47`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L47)
- `Terminal.constructor` (method) [`static/hexabot/hexabot-spinner.js:50`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L50)
- `Terminal.push` (method) [`static/hexabot/hexabot-spinner.js:84`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L84)
- `Terminal.log` (method) [`static/hexabot/hexabot-spinner.js:92`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L92)
- `Terminal.run` (method) [`static/hexabot/hexabot-spinner.js:94`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L94)
- `Terminal.setProgress` (method) [`static/hexabot/hexabot-spinner.js:96`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L96)
- `Terminal.startCommand` (method) [`static/hexabot/hexabot-spinner.js:102`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L102)
- `Terminal.update` (method) [`static/hexabot/hexabot-spinner.js:107`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L107)
- `Terminal.colorFor` (method) [`static/hexabot/hexabot-spinner.js:139`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L139)
- `Terminal.drawPrompt` (method) [`static/hexabot/hexabot-spinner.js:146`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L146)
- `Terminal.draw` (method) [`static/hexabot/hexabot-spinner.js:152`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L152)
- `Terminal.dispose` (method) [`static/hexabot/hexabot-spinner.js:206`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L206)
- `radialTexture` (function) [`static/hexabot/hexabot-spinner.js:209`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L209)
- `createHexabotSpinner` (function) [`static/hexabot/hexabot-spinner.js:223`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L223)
- `setHappy` (function) [`static/hexabot/hexabot-spinner.js:365`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L365)
- `ndc` (function) [`static/hexabot/hexabot-spinner.js:371`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L371)
- `now` (function) [`static/hexabot/hexabot-spinner.js:375`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L375)
- `onDown` (function) [`static/hexabot/hexabot-spinner.js:377`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L377)
- `onMove` (function) [`static/hexabot/hexabot-spinner.js:395`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L395)
- `onUp` (function) [`static/hexabot/hexabot-spinner.js:407`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L407)
- `resize` (function) [`static/hexabot/hexabot-spinner.js:423`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L423)
- `loop` (function) [`static/hexabot/hexabot-spinner.js:439`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/static/hexabot/hexabot-spinner.js#L439)


Next: [API_p26.md](Agent-API_p26)
