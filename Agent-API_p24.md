# API (page 24 of 28)
Previous: [API_p23.md](Agent-API_p23)

## skills/mcp_tools/facts_show.py
Depends on: [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_facts.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/facts_show.py:39`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/facts_show.py#L39) `def handle(arguments, tool_name, ctx)` -- Return the fact-store summary for a target, optionally re-parsing first.

## skills/mcp_tools/fast_run.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/fast_run.py:49`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/fast_run.py#L49) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_fast_run MCP tool.

## skills/mcp_tools/generate_report.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/generate_report.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/generate_report.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_generate_report MCP tool.

## skills/mcp_tools/get_beacons.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/get_beacons.py:20`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/get_beacons.py#L20) `def handle(arguments, tool_name, ctx)` -- Query the C2 for connected clients and return the JSON list.

## skills/mcp_tools/get_config.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/get_config.py:26`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/get_config.py#L26) `def handle(arguments, tool_name, ctx)` -- Return the full `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/payload.json)` as pretty-printed JSON text.

## skills/mcp_tools/get_llm_budget.py
Depends on: [`core/llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/llm_budget.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/get_llm_budget.py:26`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/get_llm_budget.py#L26) `def handle(arguments, tool_name, ctx)` -- Return the LLM budget status, or an unavailable marker on failure.

## skills/mcp_tools/graph_neighbors.py
Depends on: [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/graph_advisor.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/graph_neighbors.py:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/graph_neighbors.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_graph_neighbors MCP tool.

## skills/mcp_tools/graph_search.py
Depends on: [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/graph_advisor.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/graph_search.py:36`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/graph_search.py#L36) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_graph_search MCP tool.

## skills/mcp_tools/graph_suggest_next.py
Depends on: [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/graph_advisor.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/graph_suggest_next.py:35`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/graph_suggest_next.py#L35) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_graph_suggest_next MCP tool.

## skills/mcp_tools/graph_summary.py
Depends on: [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/graph_advisor.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/graph_summary.py:25`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/graph_summary.py#L25) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_graph_summary MCP tool.

## skills/mcp_tools/groq_agent.py
Depends on: [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_groq_agents.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/groq_agent.py:70`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/groq_agent.py#L70) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_groq_agent MCP tool.

## skills/mcp_tools/harness_status.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/harness_status.py:23`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/harness_status.py#L23) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_harness_status MCP tool.

## skills/mcp_tools/heartbeat_status.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/event_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/heartbeat_status.py:20`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/heartbeat_status.py#L20) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_heartbeat_status MCP tool.

## skills/mcp_tools/hive_collect.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_collect.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/hive_collect.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_collect MCP tool.

## skills/mcp_tools/hive_forget.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_forget.py:25`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/hive_forget.py#L25) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_forget MCP tool.

## skills/mcp_tools/hive_plan.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_plan.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/hive_plan.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_plan MCP tool.

## skills/mcp_tools/hive_recall.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_recall.py:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/hive_recall.py#L29) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_recall MCP tool.

## skills/mcp_tools/hive_recover.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_recover.py:31`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/hive_recover.py#L31) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_recover MCP tool.

## skills/mcp_tools/hive_result.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_result.py:22`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/hive_result.py#L22) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_result MCP tool.

## skills/mcp_tools/hive_spawn.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_spawn.py:39`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/hive_spawn.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_spawn MCP tool.

## skills/mcp_tools/hive_status.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_status.py:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/hive_status.py#L21) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_status MCP tool.

## skills/mcp_tools/inject_objective.py
Depends on: [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/inject_objective.py:52`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/inject_objective.py#L52) `def handle(arguments, tool_name, ctx)` -- Inject one objective into the queue and report the new pending count.

## skills/mcp_tools/job_status.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/job_status.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/job_status.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_job_status MCP tool.

## skills/mcp_tools/lazy_addon.py
Depends on: [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/auto_registry.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_addon.py:27`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_addon.py#L27) `def handle(arguments, tool_name, ctx)` -- List addon triggers or return matches for a service as JSON.

## skills/mcp_tools/lazy_board.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_board.py:36`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_board.py#L36) `def handle(arguments, tool_name, ctx)` -- Return one page of the broadcast board as JSON.

## skills/mcp_tools/lazy_compact.py
Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_loop.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_compact.py:35`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_compact.py#L35) `def handle(arguments, tool_name, ctx)` -- Dispatch the compaction action and return its result as JSON.

## skills/mcp_tools/lazy_delete.py
Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_loop.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_delete.py:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_delete.py#L33) `def handle(arguments, tool_name, ctx)` -- Delete or preview-delete an intent and return the result as JSON.

## skills/mcp_tools/lazy_finding.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
Imported by: [`modules/lazy_mentions.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_mentions.py)
- `handle` (function) [`skills/mcp_tools/lazy_finding.py:34`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_finding.py#L34) `def handle(arguments, tool_name, ctx)` -- Persist a finding node and return its record as JSON.

## skills/mcp_tools/lazy_hint.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_hint.py:26`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_hint.py#L26) `def handle(arguments, tool_name, ctx)` -- Create a hint node and return its record as JSON.

## skills/mcp_tools/lazy_intel.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_exposure.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_intel.py:53`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_intel.py#L53) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_lazy_intel MCP tool.

## skills/mcp_tools/lazy_mention.py
Depends on: [`modules/lazy_mentions.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_mentions.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_mention.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_mention.py#L28) `def handle(arguments, tool_name, ctx)` -- Return one page of mention items plus the next cursor as JSON.

## skills/mcp_tools/lazy_proxy.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_proxy.py:39`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_proxy.py#L39) `def handle(arguments, tool_name, ctx)` -- Dispatch the proxy action and return its status as JSON.

## skills/mcp_tools/lazy_status.py
Depends on: [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_status.py:19`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_status.py#L19) `def handle(arguments, tool_name, ctx)` -- Return the lazy-bridge status snapshot as JSON.

## skills/mcp_tools/lazy_sync.py
Depends on: [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_sync.py:19`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_sync.py#L19) `def handle(arguments, tool_name, ctx)` -- Run a full lazy-bridge sync and return its result as JSON.

## skills/mcp_tools/lazy_trace.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_trace.py:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_trace.py#L29) `def handle(arguments, tool_name, ctx)` -- Return up to the hit cap of matching activity-log entries as JSON.

## skills/mcp_tools/lazy_workspace.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazy_workspace.py:30`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazy_workspace.py#L30) `def handle(arguments, tool_name, ctx)` -- Dispatch the workspace action and return its result as JSON.

## skills/mcp_tools/lazysearch.py
Depends on: [`modules/lazy_search.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_search.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lazysearch.py:48`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lazysearch.py#L48) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_lazysearch MCP tool.

## skills/mcp_tools/list_addons.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_addons.py:20`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/list_addons.py#L20) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_addons MCP tool.

## skills/mcp_tools/list_agents.py
Depends on: [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/mcp_agent_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_agents.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/list_agents.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_agents MCP tool.

## skills/mcp_tools/list_event_rules.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/event_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_event_rules.py:25`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/list_event_rules.py#L25) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_event_rules MCP tool.

## skills/mcp_tools/list_modules.py
Depends on: [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/module_registry.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_modules.py:27`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/list_modules.py#L27) `def handle(arguments, tool_name, ctx)` -- Return discovered modules as JSON, optionally filtered by type.

## skills/mcp_tools/list_params.py
Depends on: [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/param_registry.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_params.py:36`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/list_params.py#L36) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_params MCP tool.

## skills/mcp_tools/list_plugins.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_plugins.py:17`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/list_plugins.py#L17) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_plugins MCP tool.

## skills/mcp_tools/list_sessions.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_sessions.py:26`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/list_sessions.py#L26) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_sessions MCP tool.

## skills/mcp_tools/list_targets.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/list_targets.py:30`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/list_targets.py#L30) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_list_targets MCP tool.

## skills/mcp_tools/llm_ask.py
Depends on: [`skills/lazyown_llm.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_llm.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/llm_ask.py:67`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/llm_ask.py#L67) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_llm_ask MCP tool.

## skills/mcp_tools/lolbas_list.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lolbas_list.py:34`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lolbas_list.py#L34) `def handle(arguments, tool_name, ctx)` -- Return LOLBAS techniques discovered in plugin YAML files as JSON.

## skills/mcp_tools/lolbas_use.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/lolbas_use.py:44`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/lolbas_use.py#L44) `def handle(arguments, tool_name, ctx)` -- Resolve and run one LOLBAS technique, returning command and output.

## skills/mcp_tools/loop_smoke.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/loop_smoke.py:65`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/loop_smoke.py#L65) `def handle(arguments, tool_name, ctx)` -- Run a one-leg loop smoke test and return the goal verdict.

## skills/mcp_tools/manage_permissions.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/manage_permissions.py:56`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/manage_permissions.py#L56) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_manage_permissions MCP tool.

## skills/mcp_tools/memory_recall.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py), [`skills/mcp_tools/memory_store.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/memory_store.py)
- `handle` (function) [`skills/mcp_tools/memory_recall.py:43`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/memory_recall.py#L43) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_memory_recall MCP tool.

## skills/mcp_tools/memory_store.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
Imported by: [`skills/mcp_tools/memory_recall.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/memory_recall.py)
- `handle` (function) [`skills/mcp_tools/memory_store.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/memory_store.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_memory_store MCP tool.

## skills/mcp_tools/metrics_summary.py
Depends on: [`modules/metrics.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/metrics.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/metrics_summary.py:40`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/metrics_summary.py#L40) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_metrics_summary MCP tool.

## skills/mcp_tools/misp_export.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/misp_export.py:38`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/misp_export.py#L38) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_misp_export MCP tool.

## skills/mcp_tools/next_objective.py
Depends on: [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/next_objective.py:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/next_objective.py#L29) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_next_objective MCP tool.

## skills/mcp_tools/opencode_config.py
Depends on: [`scripts/lazy_opencode_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/scripts/lazy_opencode_config.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/opencode_config.py:38`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/opencode_config.py#L38) `def handle(arguments, tool_name, ctx)` -- Patch opencode/hermes configs to the local llama.cpp server.

## skills/mcp_tools/palette.py
Depends on: [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/palette.py), [`cli/palette_command.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/palette_command.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/palette.py:41`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/palette.py#L41) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_palette MCP tool.

## skills/mcp_tools/parquet_annotate.py
Depends on: [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/parquet_annotate.py:51`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/parquet_annotate.py#L51) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_parquet_annotate MCP tool.

## skills/mcp_tools/parquet_query.py
Depends on: [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/parquet_query.py:87`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/parquet_query.py#L87) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_parquet_query MCP tool.

## skills/mcp_tools/phase_guide.py
Depends on: [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazyown_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/phase_guide.py:64`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/phase_guide.py#L64) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_phase_guide MCP tool.

## skills/mcp_tools/pipeline_list.py
Depends on: [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/pipeline_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pipeline_list.py:18`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/pipeline_list.py#L18) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_pipeline_list MCP tool.

## skills/mcp_tools/pipeline_run.py
Depends on: [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/pipeline_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pipeline_run.py:46`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/pipeline_run.py#L46) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_pipeline_run MCP tool.

## skills/mcp_tools/pipeline_status.py
Depends on: [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/pipeline_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pipeline_status.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/pipeline_status.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_pipeline_status MCP tool.

## skills/mcp_tools/pipeline_validate.py
Depends on: [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/pipeline_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pipeline_validate.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/pipeline_validate.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_pipeline_validate MCP tool.

## skills/mcp_tools/pivot_status.py
Depends on: [`modules/auto_pivot.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/auto_pivot.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pivot_status.py:27`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/pivot_status.py#L27) `def handle(arguments, tool_name, ctx)` -- Return active routes, proxychains config and next-pivot suggestion.

## skills/mcp_tools/playbook_generate.py
Depends on: [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/playbook_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/playbook_generate.py:52`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/playbook_generate.py#L52) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_playbook_generate MCP tool.

## skills/mcp_tools/playbook_run.py
Depends on: [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/playbook_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/playbook_run.py:55`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/playbook_run.py#L55) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_playbook_run MCP tool.

## skills/mcp_tools/policy_status.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/policy_status.py:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/policy_status.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_policy_status MCP tool.

## skills/mcp_tools/poll_events.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/event_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/poll_events.py:39`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/poll_events.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_poll_events MCP tool.

## skills/mcp_tools/rag_index.py
Depends on: [`modules/session_rag.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/session_rag.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/rag_index.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/rag_index.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_rag_index MCP tool.

## skills/mcp_tools/rag_query.py
Depends on: [`modules/session_rag.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/session_rag.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/rag_query.py:39`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/rag_query.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_rag_query MCP tool.

## skills/mcp_tools/rea.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/rea.py:95`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/rea.py#L95) `def handle(arguments, tool_name, ctx)` -- Run one REA CLI action against a local artifact and return a JSON envelope.

## skills/mcp_tools/reactive_suggest.py
Depends on: [`modules/reactive_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/reactive_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/reactive_suggest.py:50`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/reactive_suggest.py#L50) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_reactive_suggest MCP tool.

## skills/mcp_tools/read_prompt.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/read_prompt.py:41`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/read_prompt.py#L41) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_read_prompt MCP tool.

## skills/mcp_tools/read_session_file.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/read_session_file.py:26`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/read_session_file.py#L26) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_read_session_file MCP tool.

## skills/mcp_tools/recommend_next.py
Depends on: [`cli/recommendation.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/recommendation.py), [`cli/recommendation_signals.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/recommendation_signals.py), [`modules/recommender.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/recommender.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/recommend_next.py:25`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/recommend_next.py#L25) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_recommend_next MCP tool.

## skills/mcp_tools/rich_tui_snapshot.py
Depends on: [`modules/dashboard_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/dashboard_engine.py), [`modules/exploit_recommender.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/exploit_recommender.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/rich_tui_snapshot.py:30`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/rich_tui_snapshot.py#L30) `def handle(arguments, tool_name, ctx)` -- Return a non-interactive snapshot of the Rich TUI dashboard as JSON.

## skills/mcp_tools/run_agent.py
Depends on: [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/mcp_agent_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/run_agent.py:50`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/run_agent.py#L50) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_run_agent MCP tool.

## skills/mcp_tools/run_api.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/run_api.py:30`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/run_api.py#L30) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_run_api MCP tool.

## skills/mcp_tools/run_command.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/run_command.py:82`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/run_command.py#L82) `def handle(arguments, tool_name, ctx)` -- Pre-flight, confirm, execute and record one or more shell commands.

## skills/mcp_tools/run_command_async.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/run_command_async.py:39`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/run_command_async.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_run_command_async MCP tool.

## skills/mcp_tools/search_tools.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/search_tools.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/search_tools.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_search_tools MCP tool.

## skills/mcp_tools/searchsploit.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/searchsploit.py:79`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/searchsploit.py#L79) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_searchsploit MCP tool.

## skills/mcp_tools/session_diff.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_diff.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/session_diff.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_diff MCP tool.

## skills/mcp_tools/session_init.py
Depends on: [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/killchain.py), [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazyown_bridge.py), [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_init.py:59`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/session_init.py#L59) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_init MCP tool.

## skills/mcp_tools/session_resume.py
Depends on: [`skills/lazyown_session.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_resume.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/session_resume.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_resume MCP tool.

## skills/mcp_tools/session_state.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_state.py:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/session_state.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_state MCP tool.

## skills/mcp_tools/session_status.py
Depends on: [`modules/session_reader.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/session_reader.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_status.py:43`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/session_status.py#L43) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_status MCP tool.

## skills/mcp_tools/set_active_target.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/set_active_target.py:35`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/set_active_target.py#L35) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_set_active_target MCP tool.

## skills/mcp_tools/set_config.py
Depends on: [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/payload_schema.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/set_config.py:36`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/set_config.py#L36) `def handle(arguments, tool_name, ctx)` -- Coerce and persist one payload key, refusing to null an existing value.
- `coerce_value` (function) [`skills/mcp_tools/set_config.py:46`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/set_config.py#L46) `def coerce_value(coerce_key, coerce_value_in)`

## skills/mcp_tools/soul.py
Depends on: [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/soul.py:42`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/soul.py#L42) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_soul MCP tool.

## skills/mcp_tools/stealth.py
Depends on: [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/autonomous_exploit_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/stealth.py:35`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/stealth.py#L35) `def handle(arguments, tool_name, ctx)` -- Set the stealth level on the exploit engine and persist it to config.

## skills/mcp_tools/subagent_run.py
Depends on: [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/mcp_agent_bridge.py), [`skills/lazyown_session.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/subagent_run.py:45`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/subagent_run.py#L45) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_subagent_run MCP tool.

## skills/mcp_tools/swan_ensemble.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py)
- `handle` (function) [`skills/mcp_tools/swan_ensemble.py:48`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/swan_ensemble.py#L48) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_swan_ensemble MCP tool.

## skills/mcp_tools/swan_route.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py)
- `handle` (function) [`skills/mcp_tools/swan_route.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/swan_route.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_swan_route MCP tool.

## skills/mcp_tools/swan_run.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py)
- `handle` (function) [`skills/mcp_tools/swan_run.py:45`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/swan_run.py#L45) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_swan_run MCP tool.

## skills/mcp_tools/swan_status.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py)
- `handle` (function) [`skills/mcp_tools/swan_status.py:23`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/swan_status.py#L23) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_swan_status MCP tool.

## skills/mcp_tools/target_context.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/target_context.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/target_context.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_target_context MCP tool.

## skills/mcp_tools/tasks_cleanup.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/tasks_cleanup.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/tasks_cleanup.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_tasks_cleanup MCP tool.

## skills/mcp_tools/threat_model.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/threat_model.py:44`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/threat_model.py#L44) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_threat_model MCP tool.

## skills/mcp_tools/timeline.py
Depends on: [`modules/timeline_narrator.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/timeline_narrator.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/timeline.py:34`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/timeline.py#L34) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_timeline MCP tool.

## skills/mcp_tools/ttp_chain.py
Depends on: [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/atomic_resolver.py), [`modules/ttpscope_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/ttpscope_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/ttp_chain.py:47`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/ttp_chain.py#L47) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_ttp_chain MCP tool.

## skills/mcp_tools/unified_dashboard.py
Depends on: [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/unified_dashboard.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/unified_dashboard.py:34`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/unified_dashboard.py#L34) `def handle(arguments, tool_name, ctx)` -- Render the unified dashboard as text, or JSON when requested.

## skills/mcp_tools/winbox_eventlogs.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_eventlogs.py:36`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/winbox_eventlogs.py#L36) `def handle(arguments, tool_name, ctx)` -- Query Windows event logs inside the WinBox guest.

## skills/mcp_tools/winbox_exec.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_exec.py:38`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/winbox_exec.py#L38) `def handle(arguments, tool_name, ctx)` -- Execute a command inside the WinBox guest as SYSTEM or a local user.

## skills/mcp_tools/winbox_gym_list.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_gym_list.py:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/winbox_gym_list.py#L21) `def handle(arguments, tool_name, ctx)` -- List WinBox gym vectors and validate the index/exploit/chain matrix.

## skills/mcp_tools/winbox_gym_plan.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_gym_plan.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/winbox_gym_plan.py#L32) `def handle(arguments, tool_name, ctx)` -- Build the ordered WinBox gym attack plan for a target.

## skills/mcp_tools/winbox_gym_run.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_gym_run.py:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/winbox_gym_run.py#L33) `def handle(arguments, tool_name, ctx)` -- Run the WinBox gym matrix against the lab VM and verify captures.

## skills/mcp_tools/winbox_snapshot.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_snapshot.py:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/winbox_snapshot.py#L29) `def handle(arguments, tool_name, ctx)` -- Manage WinBox snapshots: list, create or restore a rollback point.

## skills/mcp_tools/winbox_status.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_status.py:22`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/winbox_status.py#L22) `def handle(arguments, tool_name, ctx)` -- Report WinBox lab readiness, VM state and autonomous-loop attackability.

## skills/mcp_tools/winbox_tools.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_tools.py:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/winbox_tools.py#L29) `def handle(arguments, tool_name, ctx)` -- Manage tools staged into the WinBox guest (list, add, remove).

## skills/mcp_tools/winbox_vm.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_vm.py:36`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/winbox_vm.py#L36) `def handle(arguments, tool_name, ctx)` -- Drive WinBox VM lifecycle: bootstrap, up, down, suspend, status.

## skills/sessions_watcher.py
Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/logging.py), [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/event_engine.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/logging_config.py), [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_facts.py), [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py)
Imported by: [`skills/lazyown_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_daemon.py)
- `_Handler.on_created` (method) [`skills/sessions_watcher.py:376`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/sessions_watcher.py#L376) `def on_created(self, event)`
- `_Handler.on_modified` (method) [`skills/sessions_watcher.py:380`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/sessions_watcher.py#L380) `def on_modified(self, event)`
- `main` (function) [`skills/sessions_watcher.py:430`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/sessions_watcher.py#L430) `def main()`

## skills/setup.sh
- `info` (function) [`skills/setup.sh:15`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/setup.sh#L15)
- `warn` (function) [`skills/setup.sh:16`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/setup.sh#L16)
- `die` (function) [`skills/setup.sh:17`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/setup.sh#L17)
- `paths_for_sudo` (function) [`skills/setup.sh:61`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/setup.sh#L61) -- Collect paths that exist on this system
- `add_nopasswd` (function) [`skills/setup.sh:92`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/setup.sh#L92)

## skills/swan_agent.py
Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/logging.py), [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/detection_oracle.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/logging_config.py), [`modules/moe_router.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/moe_router.py), [`modules/rl_trainer.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/rl_trainer.py), [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/hive_mind.py), [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_groq_agents.py), [`skills/lazyown_policy.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py)
Imported by: [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/loop_ai_bridge.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/mcp_tools/swan_ensemble.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/swan_ensemble.py), [`skills/mcp_tools/swan_route.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/swan_route.py), [`skills/mcp_tools/swan_run.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/swan_run.py), [`skills/mcp_tools/swan_status.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/swan_status.py), [`skills/unified_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/unified_orchestrator.py), [`tests/test_moe_rl_swan.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_moe_rl_swan.py)
- `SwanResult.is_success` (method) [`skills/swan_agent.py:167`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L167) `def is_success(self)`
- `IResultAggregator.aggregate` (method) [`skills/swan_agent.py:209`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L209) `def aggregate(self, task_type, goal, votes)` -- Return (synthesis_text, consensus_confidence).
- `ISwanOrchestrator.run` (method) [`skills/swan_agent.py:226`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L226) `def run(self, task_type, goal, engagement_phase, timeout)` -- Execute with the best single expert and return result.
- `ISwanOrchestrator.ensemble_run` (method) [`skills/swan_agent.py:236`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L236) `def ensemble_run(self, task_type, goal, n_experts, engagement_phase, timeout)` -- Execute with top-N experts in parallel and synthesize results.
- `WeightedTextAggregator.aggregate` (method) [`skills/swan_agent.py:264`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L264) `def aggregate(self, task_type, goal, votes)`
- `ExpertExecutor.execute` (method) [`skills/swan_agent.py:351`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L351) `def execute(self, expert_id, backend, model, goal, task_type, timeout, api_key)` -- Run the expert and return a SwanResult.
- `OutcomeEvaluator.evaluate` (method) [`skills/swan_agent.py:479`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L479) `def evaluate(self, result, task_type)` -- Return (reward, detection_prob).
- `SwanOrchestrator.__init__` (method) [`skills/swan_agent.py:572`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L572) `def __init__(self, executor, evaluator, aggregator, api_key)`
- `SwanOrchestrator.run` (method) [`skills/swan_agent.py:592`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L592) `def run(self, task_type, goal, engagement_phase, timeout)` -- Execute the task with the best single expert selected by the MoE+RL router.
- `SwanOrchestrator.ensemble_run` (method) [`skills/swan_agent.py:680`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L680) `def ensemble_run(self, task_type, goal, n_experts, engagement_phase, timeout)` -- Execute with top-N experts in parallel and synthesize results.
- `SwanOrchestrator.status` (method) [`skills/swan_agent.py:763`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L763) `def status(self)` -- Return a diagnostic snapshot of the SWAN system.
- `mcp_swan_run` (function) [`skills/swan_agent.py:945`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L945) `def mcp_swan_run(task_type, goal, phase)` -- Route and execute a task with the best MoE+RL-selected expert.
- `mcp_swan_ensemble` (function) [`skills/swan_agent.py:968`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L968) `def mcp_swan_ensemble(task_type, goal, n_experts, phase)` -- Run top-N experts in parallel and return a synthesized result.
- `mcp_swan_status` (function) [`skills/swan_agent.py:996`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L996) `def mcp_swan_status()` -- Return SWAN system status: expert weights, RL epsilon, performance.
- `mcp_swan_route` (function) [`skills/swan_agent.py:1003`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L1003) `def mcp_swan_route(task_type, goal)` -- Show which expert would be selected for a task without executing.
- `get_swan` (function) [`skills/swan_agent.py:1039`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py#L1039) `def get_swan(api_key)` -- Return (or create) the module-level singleton SwanOrchestrator.

## skills/toposwarm_autonomous.py
Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/logging.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/logging_config.py), [`modules/reactive_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/reactive_engine.py), [`modules/toposwarm_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/toposwarm_bridge.py)
- `PentestState.add_finding` (method) [`skills/toposwarm_autonomous.py:145`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/toposwarm_autonomous.py#L145) `def add_finding(self, phase_name, text)`
- `PentestState.summary` (method) [`skills/toposwarm_autonomous.py:149`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/toposwarm_autonomous.py#L149) `def summary(self)`
- `PentestState.to_dict` (method) [`skills/toposwarm_autonomous.py:160`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/toposwarm_autonomous.py#L160) `def to_dict(self)`
- `AutonomousAgent.__init__` (method) [`skills/toposwarm_autonomous.py:310`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/toposwarm_autonomous.py#L310) `def __init__(self, state, no_model, verbose, effort, max_phases, json_out)`
- `AutonomousAgent.run` (method) [`skills/toposwarm_autonomous.py:432`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/toposwarm_autonomous.py#L432) `def run(self, start_phase)`
- `main` (function) [`skills/toposwarm_autonomous.py:489`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/toposwarm_autonomous.py#L489) `def main(argv)`


Next: [API_p25.md](Agent-API_p25)
