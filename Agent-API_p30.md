# API (page 30 of 34)
Previous: [API_p29.md](Agent-API_p29)

## skills/mcp_tools/memory_store.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
Imported by: [`skills/mcp_tools/memory_recall.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/memory_recall.py)
- `handle` (function) [`skills/mcp_tools/memory_store.py:32`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/memory_store.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_memory_store MCP tool.

## skills/mcp_tools/metrics_summary.py
Depends on: [`modules/metrics.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/metrics.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/metrics_summary.py:40`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/metrics_summary.py#L40) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_metrics_summary MCP tool.

## skills/mcp_tools/misp_export.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/misp_export.py:38`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/misp_export.py#L38) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_misp_export MCP tool.

## skills/mcp_tools/next_objective.py
Depends on: [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_objective.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/next_objective.py:29`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/next_objective.py#L29) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_next_objective MCP tool.

## skills/mcp_tools/opencode_config.py
Depends on: [`scripts/lazy_opencode_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/lazy_opencode_config.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/opencode_config.py:38`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/opencode_config.py#L38) `def handle(arguments, tool_name, ctx)` -- Patch opencode/hermes configs to the local llama.cpp server.

## skills/mcp_tools/palette.py
Depends on: [`cli/palette.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/palette.py), [`cli/palette_command.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/palette_command.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/palette.py:41`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/palette.py#L41) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_palette MCP tool.

## skills/mcp_tools/parquet_annotate.py
Depends on: [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_parquet_db.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/parquet_annotate.py:51`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/parquet_annotate.py#L51) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_parquet_annotate MCP tool.

## skills/mcp_tools/parquet_query.py
Depends on: [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_parquet_db.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/parquet_query.py:87`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/parquet_query.py#L87) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_parquet_query MCP tool.

## skills/mcp_tools/phase_guide.py
Depends on: [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazyown_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/phase_guide.py:64`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/phase_guide.py#L64) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_phase_guide MCP tool.

## skills/mcp_tools/pipeline_list.py
Depends on: [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/pipeline_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pipeline_list.py:18`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/pipeline_list.py#L18) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_pipeline_list MCP tool.

## skills/mcp_tools/pipeline_run.py
Depends on: [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/pipeline_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pipeline_run.py:46`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/pipeline_run.py#L46) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_pipeline_run MCP tool.

## skills/mcp_tools/pipeline_status.py
Depends on: [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/pipeline_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pipeline_status.py:28`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/pipeline_status.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_pipeline_status MCP tool.

## skills/mcp_tools/pipeline_validate.py
Depends on: [`modules/pipeline_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/pipeline_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pipeline_validate.py:28`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/pipeline_validate.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_pipeline_validate MCP tool.

## skills/mcp_tools/pivot_status.py
Depends on: [`modules/auto_pivot.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_pivot.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/pivot_status.py:27`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/pivot_status.py#L27) `def handle(arguments, tool_name, ctx)` -- Return active routes, proxychains config and next-pivot suggestion.

## skills/mcp_tools/playbook_generate.py
Depends on: [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/playbook_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/playbook_generate.py:52`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/playbook_generate.py#L52) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_playbook_generate MCP tool.

## skills/mcp_tools/playbook_run.py
Depends on: [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/playbook_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/playbook_run.py:55`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/playbook_run.py#L55) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_playbook_run MCP tool.

## skills/mcp_tools/policy_status.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/policy_status.py:33`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/policy_status.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_policy_status MCP tool.

## skills/mcp_tools/poll_events.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/event_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/poll_events.py:39`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/poll_events.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_poll_events MCP tool.

## skills/mcp_tools/search_tools.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/search_tools.py:37`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/search_tools.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_search_tools MCP tool.

## skills/mcp_tools/searchsploit.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/searchsploit.py:79`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/searchsploit.py#L79) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_searchsploit MCP tool.

## skills/mcp_tools/session_diff.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_diff.py:32`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/session_diff.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_diff MCP tool.

## skills/mcp_tools/session_init.py
Depends on: [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/killchain.py), [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazyown_bridge.py), [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_init.py:59`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/session_init.py#L59) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_init MCP tool.

## skills/mcp_tools/session_resume.py
Depends on: [`skills/lazyown_session.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_session.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_resume.py:37`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/session_resume.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_resume MCP tool.

## skills/mcp_tools/session_state.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_state.py:33`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/session_state.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_state MCP tool.

## skills/mcp_tools/session_status.py
Depends on: [`modules/session_reader.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/session_reader.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/session_status.py:43`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/session_status.py#L43) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_session_status MCP tool.

## skills/mcp_tools/set_active_target.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/set_active_target.py:35`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/set_active_target.py#L35) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_set_active_target MCP tool.

## skills/mcp_tools/set_config.py
Depends on: [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py), [`sdk/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/set_config.py:37`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/set_config.py#L37) `def handle(arguments, tool_name, ctx)` -- Coerce, validate and persist one payload key via the SDK facade.

## skills/mcp_tools/soul.py
Depends on: [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_objective.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/soul.py:42`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/soul.py#L42) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_soul MCP tool.

## skills/mcp_tools/stealth.py
Depends on: [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/autonomous_exploit_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/stealth.py:35`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/stealth.py#L35) `def handle(arguments, tool_name, ctx)` -- Set the stealth level on the exploit engine and persist it to config.

## skills/mcp_tools/subagent_run.py
Depends on: [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mcp_agent_bridge.py), [`skills/lazyown_session.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_session.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/subagent_run.py:45`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/subagent_run.py#L45) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_subagent_run MCP tool.

## skills/mcp_tools/swan_ensemble.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py)
- `handle` (function) [`skills/mcp_tools/swan_ensemble.py:48`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/swan_ensemble.py#L48) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_swan_ensemble MCP tool.

## skills/mcp_tools/swan_route.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py)
- `handle` (function) [`skills/mcp_tools/swan_route.py:37`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/swan_route.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_swan_route MCP tool.

## skills/mcp_tools/swan_run.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py)
- `handle` (function) [`skills/mcp_tools/swan_run.py:45`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/swan_run.py#L45) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_swan_run MCP tool.

## skills/mcp_tools/swan_status.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py)
- `handle` (function) [`skills/mcp_tools/swan_status.py:23`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/swan_status.py#L23) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_swan_status MCP tool.

## skills/mcp_tools/target_context.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/target_context.py:37`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/target_context.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_target_context MCP tool.

## skills/mcp_tools/tasks_cleanup.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/tasks_cleanup.py:37`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/tasks_cleanup.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_tasks_cleanup MCP tool.

## skills/mcp_tools/threat_model.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/threat_model.py:44`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/threat_model.py#L44) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_threat_model MCP tool.

## skills/mcp_tools/timeline.py
Depends on: [`modules/timeline_narrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/timeline_narrator.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/timeline.py:34`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/timeline.py#L34) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_timeline MCP tool.

## skills/mcp_tools/ttp_chain.py
Depends on: [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_resolver.py), [`modules/ttpscope_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ttpscope_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/ttp_chain.py:47`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/ttp_chain.py#L47) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_ttp_chain MCP tool.

## skills/mcp_tools/unified_dashboard.py
Depends on: [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/unified_dashboard.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/unified_dashboard.py:34`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/unified_dashboard.py#L34) `def handle(arguments, tool_name, ctx)` -- Render the unified dashboard as text, or JSON when requested.

## skills/mcp_tools/winbox_eventlogs.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_eventlogs.py:36`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/winbox_eventlogs.py#L36) `def handle(arguments, tool_name, ctx)` -- Query Windows event logs inside the WinBox guest.

## skills/mcp_tools/winbox_exec.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_exec.py:38`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/winbox_exec.py#L38) `def handle(arguments, tool_name, ctx)` -- Execute a command inside the WinBox guest as SYSTEM or a local user.

## skills/mcp_tools/winbox_gym_list.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_gym_list.py:21`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/winbox_gym_list.py#L21) `def handle(arguments, tool_name, ctx)` -- List WinBox gym vectors and validate the index/exploit/chain matrix.

## skills/mcp_tools/winbox_gym_plan.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_gym_plan.py:32`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/winbox_gym_plan.py#L32) `def handle(arguments, tool_name, ctx)` -- Build the ordered WinBox gym attack plan for a target.

## skills/mcp_tools/winbox_gym_run.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_gym_run.py:33`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/winbox_gym_run.py#L33) `def handle(arguments, tool_name, ctx)` -- Run the WinBox gym matrix against the lab VM and verify captures.

## skills/mcp_tools/winbox_snapshot.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_snapshot.py:29`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/winbox_snapshot.py#L29) `def handle(arguments, tool_name, ctx)` -- Manage WinBox snapshots: list, create or restore a rollback point.

## skills/mcp_tools/winbox_status.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_status.py:22`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/winbox_status.py#L22) `def handle(arguments, tool_name, ctx)` -- Report WinBox lab readiness, VM state and autonomous-loop attackability.

## skills/mcp_tools/winbox_tools.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_tools.py:29`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/winbox_tools.py#L29) `def handle(arguments, tool_name, ctx)` -- Manage tools staged into the WinBox guest (list, add, remove).

## skills/mcp_tools/winbox_vm.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/winbox_vm.py:36`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/winbox_vm.py#L36) `def handle(arguments, tool_name, ctx)` -- Drive WinBox VM lifecycle: bootstrap, up, down, suspend, status.

## skills/sessions_watcher.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/event_engine.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/logging_config.py), [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_facts.py), [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_objective.py)
Imported by: [`skills/lazyown_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_daemon.py)
- `_Handler.on_created` (method) [`skills/sessions_watcher.py:376`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/sessions_watcher.py#L376) `def on_created(self, event)`
- `_Handler.on_modified` (method) [`skills/sessions_watcher.py:380`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/sessions_watcher.py#L380) `def on_modified(self, event)`
- `main` (function) [`skills/sessions_watcher.py:430`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/sessions_watcher.py#L430) `def main()`

## skills/setup.sh
- `info` (function) [`skills/setup.sh:15`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/setup.sh#L15)
- `warn` (function) [`skills/setup.sh:16`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/setup.sh#L16)
- `die` (function) [`skills/setup.sh:17`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/setup.sh#L17)
- `paths_for_sudo` (function) [`skills/setup.sh:61`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/setup.sh#L61) -- Collect paths that exist on this system
- `add_nopasswd` (function) [`skills/setup.sh:92`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/setup.sh#L92)

## skills/swan_agent.py
Depends on: [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/detection_oracle.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/logging_config.py), [`modules/moe_router.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/moe_router.py), [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/hive_mind.py), [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_groq_agents.py), [`skills/lazyown_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_policy.py)
Imported by: [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/daemon_selectors.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_ai_bridge.py), [`skills/mcp_tools/swan_ensemble.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/swan_ensemble.py), [`skills/mcp_tools/swan_route.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/swan_route.py), [`skills/mcp_tools/swan_run.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/swan_run.py), [`skills/mcp_tools/swan_status.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/swan_status.py), [`skills/unified_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py), [`tests/test_moe_rl_swan.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_moe_rl_swan.py)
- `SwanResult.is_success` (method) [`skills/swan_agent.py:167`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L167) `def is_success(self)`
- `IResultAggregator.aggregate` (method) [`skills/swan_agent.py:209`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L209) `def aggregate(self, task_type, goal, votes)` -- Return (synthesis_text, consensus_confidence).
- `ISwanOrchestrator.run` (method) [`skills/swan_agent.py:226`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L226) `def run(self, task_type, goal, engagement_phase, timeout)` -- Execute with the best single expert and return result.
- `ISwanOrchestrator.ensemble_run` (method) [`skills/swan_agent.py:236`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L236) `def ensemble_run(self, task_type, goal, n_experts, engagement_phase, timeout)` -- Execute with top-N experts in parallel and synthesize results.
- `WeightedTextAggregator.aggregate` (method) [`skills/swan_agent.py:264`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L264) `def aggregate(self, task_type, goal, votes)`
- `ExpertExecutor.execute` (method) [`skills/swan_agent.py:351`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L351) `def execute(self, expert_id, backend, model, goal, task_type, timeout, api_key)` -- Run the expert and return a SwanResult.
- `OutcomeEvaluator.evaluate` (method) [`skills/swan_agent.py:479`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L479) `def evaluate(self, result, task_type)` -- Return (reward, detection_prob).
- `SwanOrchestrator.__init__` (method) [`skills/swan_agent.py:572`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L572) `def __init__(self, executor, evaluator, aggregator, api_key)`
- `SwanOrchestrator.run` (method) [`skills/swan_agent.py:592`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L592) `def run(self, task_type, goal, engagement_phase, timeout)` -- Execute the task with the best single expert selected by the MoE+RL router.
- `SwanOrchestrator.ensemble_run` (method) [`skills/swan_agent.py:680`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L680) `def ensemble_run(self, task_type, goal, n_experts, engagement_phase, timeout)` -- Execute with top-N experts in parallel and synthesize results.
- `SwanOrchestrator.status` (method) [`skills/swan_agent.py:763`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L763) `def status(self)` -- Return a diagnostic snapshot of the SWAN system.
- `mcp_swan_run` (function) [`skills/swan_agent.py:945`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L945) `def mcp_swan_run(task_type, goal, phase)` -- Route and execute a task with the best MoE+RL-selected expert.
- `mcp_swan_ensemble` (function) [`skills/swan_agent.py:968`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L968) `def mcp_swan_ensemble(task_type, goal, n_experts, phase)` -- Run top-N experts in parallel and return a synthesized result.
- `mcp_swan_status` (function) [`skills/swan_agent.py:996`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L996) `def mcp_swan_status()` -- Return SWAN system status: expert weights, RL epsilon, performance.
- `mcp_swan_route` (function) [`skills/swan_agent.py:1003`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L1003) `def mcp_swan_route(task_type, goal)` -- Show which expert would be selected for a task without executing.
- `get_swan` (function) [`skills/swan_agent.py:1039`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py#L1039) `def get_swan(api_key)` -- Return (or create) the module-level singleton SwanOrchestrator.

## skills/toposwarm_autonomous.py
Depends on: [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/logging_config.py), [`modules/toposwarm_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/toposwarm_bridge.py)
- `PentestState.add_finding` (method) [`skills/toposwarm_autonomous.py:145`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/toposwarm_autonomous.py#L145) `def add_finding(self, phase_name, text)`
- `PentestState.summary` (method) [`skills/toposwarm_autonomous.py:149`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/toposwarm_autonomous.py#L149) `def summary(self)`
- `PentestState.to_dict` (method) [`skills/toposwarm_autonomous.py:160`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/toposwarm_autonomous.py#L160) `def to_dict(self)`
- `AutonomousAgent.__init__` (method) [`skills/toposwarm_autonomous.py:310`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/toposwarm_autonomous.py#L310) `def __init__(self, state, no_model, verbose, effort, max_phases, json_out)`
- `AutonomousAgent.run` (method) [`skills/toposwarm_autonomous.py:432`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/toposwarm_autonomous.py#L432) `def run(self, start_phase)`
- `main` (function) [`skills/toposwarm_autonomous.py:489`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/toposwarm_autonomous.py#L489) `def main(argv)`

## skills/unified_orchestrator.py
Depends on: [`modules/engage_summary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/engage_summary.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py), [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/hive_mind.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/swan_agent.py)
Imported by: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`tests/test_improvements_spec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_improvements_spec.py)
- `OrchestratorConfig.from_payload` (method) [`skills/unified_orchestrator.py:111`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L111) `def from_payload(cls, payload)` -- Return a config with `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/payload.json)` overrides applied.
- `OrchestratorGoal.with_defaults` (method) [`skills/unified_orchestrator.py:156`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L156) `def with_defaults(self, config)` -- Return a copy with empty fields populated from ``config``.
- `OrchestratorResult.to_dict` (method) [`skills/unified_orchestrator.py:197`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L197) `def to_dict(self)` -- Return a JSON-serialisable dictionary of the result.
- `IOrchestratorBackend.available` (method) [`skills/unified_orchestrator.py:215`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L215) `def available(self)` -- Return ``True`` when this backend can satisfy a request.
- `IOrchestratorBackend.run` (method) [`skills/unified_orchestrator.py:219`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L219) `def run(self, goal)` -- Execute ``goal`` and return a normalised :class:`OrchestratorResult`.
- `EventBus.__init__` (method) [`skills/unified_orchestrator.py:233`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L233) `def __init__(self, config, root)` -- Bind the bus to the active config.
- `EventBus.path` (method) [`skills/unified_orchestrator.py:252`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L252) `def path(self)` -- Return the resolved event file path.
- `EventBus.emit` (method) [`skills/unified_orchestrator.py:256`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L256) `def emit(self, event)` -- Append a single sanitised event to the bus.
- `BackendRegistry.__init__` (method) [`skills/unified_orchestrator.py:303`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L303) `def __init__(self, backends)` -- Bind the registry to a fixed-order tuple of backends.
- `BackendRegistry.names` (method) [`skills/unified_orchestrator.py:327`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L327) `def names(self)` -- Return the registered backend names in declaration order.
- `BackendRegistry.get` (method) [`skills/unified_orchestrator.py:331`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L331) `def get(self, name)` -- Return the backend registered as ``name`` or ``None``.
- `BackendRegistry.available` (method) [`skills/unified_orchestrator.py:335`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L335) `def available(self)` -- Return every backend that currently reports availability.
- `RouterPolicy.__init__` (method) [`skills/unified_orchestrator.py:347`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L347) `def __init__(self, config, registry)` -- Bind the policy to config and backend registry.
- `RouterPolicy.choose` (method) [`skills/unified_orchestrator.py:352`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L352) `def choose(self, goal)` -- Return the backend that should execute ``goal``.
- `DaemonBackend.__init__` (method) [`skills/unified_orchestrator.py:413`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L413) `def __init__(self, config, factory, payload)` -- Bind to config, optional engine factory and payload mapping.
- `DaemonBackend.available` (method) [`skills/unified_orchestrator.py:435`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L435) `def available(self)` -- Return ``True`` when the underlying engine can be imported.
- `DaemonBackend.run` (method) [`skills/unified_orchestrator.py:445`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L445) `def run(self, goal)` -- Execute a single-target kill-chain engagement.
- `DaemonBackend.effective_target` (method) [`skills/unified_orchestrator.py:489`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L489) `def effective_target(self, goal)` -- Return the daemon target this backend would use for ``goal``.
- `HiveBackend.__init__` (method) [`skills/unified_orchestrator.py:622`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L622) `def __init__(self, config, factory)` -- Bind to config and an optional queen factory.
- `HiveBackend.available` (method) [`skills/unified_orchestrator.py:631`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L631) `def available(self)` -- Return ``True`` when the hive engine is importable.
- `HiveBackend.run` (method) [`skills/unified_orchestrator.py:641`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L641) `def run(self, goal)` -- Plan, dispatch, collect and synthesise via the hive.
- `SwanBackend.__init__` (method) [`skills/unified_orchestrator.py:723`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L723) `def __init__(self, config, factory)` -- Bind to config and an optional orchestrator factory.
- `SwanBackend.available` (method) [`skills/unified_orchestrator.py:732`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L732) `def available(self)` -- Return ``True`` when the SWAN engine is importable.
- `SwanBackend.run` (method) [`skills/unified_orchestrator.py:742`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L742) `def run(self, goal)` -- Execute a single SWAN task and normalise the result.
- `GoalValidator.__init__` (method) [`skills/unified_orchestrator.py:826`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L826) `def __init__(self, config)` -- Bind the validator to the active configuration.
- `GoalValidator.validate` (method) [`skills/unified_orchestrator.py:830`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L830) `def validate(self, goal, mode, phase, task_type, target, drones, timeout, api_key, metadata)` -- Return a normalised goal or raise :class:`ValueError`.
- `UnifiedOrchestrator.__init__` (method) [`skills/unified_orchestrator.py:886`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L886) `def __init__(self, config, registry, router, validator, bus)` -- Bind the orchestrator to its collaborators.
- `UnifiedOrchestrator.backends` (method) [`skills/unified_orchestrator.py:902`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L902) `def backends(self)` -- Return the registered backend names in declaration order.
- `UnifiedOrchestrator.execute` (method) [`skills/unified_orchestrator.py:906`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L906) `def execute(self, goal, mode, phase, task_type, target, drones, timeout, api_key, metadata)` -- Validate, route, execute and emit one goal end-to-end.
- `build_default_orchestrator` (function) [`skills/unified_orchestrator.py:1007`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/unified_orchestrator.py#L1007) `def build_default_orchestrator(payload, sessions_dir)` -- Wire the canonical three-backend orchestrator.

## skills/update_knowledge.py
Depends on: [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/logging_config.py), [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_parquet_db.py)
- `main` (function) [`skills/update_knowledge.py:40`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/update_knowledge.py#L40) `def main(argv)`

## slack_c2_bot.py
Depends on: [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/parsers.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`modules/llm_adapter.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_adapter.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/utils.py)
- `SecureSessionManager.__init__` (method) [`slack_c2_bot.py:32`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L32) `def __init__(self)`
- `SecureSessionManager.register_failed_attempt` (method) [`slack_c2_bot.py:37`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L37) `def register_failed_attempt(self, user_id)`
- `SecureSessionManager.check_lockout` (method) [`slack_c2_bot.py:45`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L45) `def check_lockout(self, user_id)`
- `SecureSessionManager.check_rate_limit` (method) [`slack_c2_bot.py:55`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L55) `def check_rate_limit(self, user_id)`
- `SecureSessionManager.create_session` (method) [`slack_c2_bot.py:66`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L66) `def create_session(self, user_id)`
- `SecureSessionManager.validate_session` (method) [`slack_c2_bot.py:74`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L74) `def validate_session(self, user_id)`
- `SecureSessionManager.set_client` (method) [`slack_c2_bot.py:84`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L84) `def set_client(self, user_id, client_id)`
- `SecureSessionManager.get_client` (method) [`slack_c2_bot.py:88`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L88) `def get_client(self, user_id)`
- `capture_shell_output` (function) [`slack_c2_bot.py:98`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L98) `def capture_shell_output(cmd)`
- `handle_message` (function) [`slack_c2_bot.py:116`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L116) `def handle_message(event, say, logger)`
- `cmd_addcli` (function) [`slack_c2_bot.py:180`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L180) `def cmd_addcli(ack, respond, command)`
- `cmd_clients` (function) [`slack_c2_bot.py:198`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L198) `def cmd_clients(ack, respond, command)`
- `cmd_download` (function) [`slack_c2_bot.py:214`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L214) `def cmd_download(ack, respond, command)`
- `handle_file` (function) [`slack_c2_bot.py:245`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L245) `def handle_file(event, say, logger)`
- `mentioned` (function) [`slack_c2_bot.py:257`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/slack_c2_bot.py#L257) `def mentioned(ack, say, event)`

## static/hexabot/hexabot-spinner.js
Depends on: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/assign.py)
- `rand` (function) [`static/hexabot/hexabot-spinner.js:46`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L46)
- `clamp` (function) [`static/hexabot/hexabot-spinner.js:47`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L47)
- `Terminal.constructor` (method) [`static/hexabot/hexabot-spinner.js:50`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L50)
- `Terminal.push` (method) [`static/hexabot/hexabot-spinner.js:84`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L84)
- `Terminal.log` (method) [`static/hexabot/hexabot-spinner.js:92`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L92)
- `Terminal.run` (method) [`static/hexabot/hexabot-spinner.js:94`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L94)
- `Terminal.setProgress` (method) [`static/hexabot/hexabot-spinner.js:96`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L96)
- `Terminal.startCommand` (method) [`static/hexabot/hexabot-spinner.js:102`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L102)
- `Terminal.update` (method) [`static/hexabot/hexabot-spinner.js:107`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L107)
- `Terminal.colorFor` (method) [`static/hexabot/hexabot-spinner.js:139`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L139)
- `Terminal.drawPrompt` (method) [`static/hexabot/hexabot-spinner.js:146`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L146)
- `Terminal.draw` (method) [`static/hexabot/hexabot-spinner.js:152`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L152)
- `Terminal.dispose` (method) [`static/hexabot/hexabot-spinner.js:206`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L206)
- `radialTexture` (function) [`static/hexabot/hexabot-spinner.js:209`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L209)
- `createHexabotSpinner` (function) [`static/hexabot/hexabot-spinner.js:223`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L223)
- `setHappy` (function) [`static/hexabot/hexabot-spinner.js:365`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L365)
- `ndc` (function) [`static/hexabot/hexabot-spinner.js:371`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L371)
- `now` (function) [`static/hexabot/hexabot-spinner.js:375`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L375)
- `onDown` (function) [`static/hexabot/hexabot-spinner.js:377`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L377)
- `onMove` (function) [`static/hexabot/hexabot-spinner.js:395`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L395)
- `onUp` (function) [`static/hexabot/hexabot-spinner.js:407`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L407)
- `resize` (function) [`static/hexabot/hexabot-spinner.js:423`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L423)
- `loop` (function) [`static/hexabot/hexabot-spinner.js:439`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/hexabot/hexabot-spinner.js#L439)

## static/js/3d-force-graph-1.73.4.min.js
Depends on: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/assign.py), [`lazyown-docker/init.sh`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown-docker/init.sh), [`modules/exp.c`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/exp.c), [`modules/loop/graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/graph.py)
- `is` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `newNode` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `update` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `insertBodies` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `insert` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `isSamePosition` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `updateBoundingBox` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `resetBoundingBox` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `Te` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `t` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `c` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `e` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `t` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `t` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `Vr` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `e` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `l` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `y` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `n` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `u` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `s` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `g` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `c` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `b` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `u` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `e` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `differentBody` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `coefficient` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `r` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `e` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `h` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `v` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `n` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `l` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `r` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `s` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `n` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `e` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `t` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `hh` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `s` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `a` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `Hh` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `e` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `Jh` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `e` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `y` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `uu` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `n` (function) [`static/js/3d-force-graph-1.73.4.min.js:2`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L2) -- Version 1.73.4 3d-force-graph - https://github.com/vasturiano/3d-force-graph
- `t` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `that` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `signature` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `signature` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `signature` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `t` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `n` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `r` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `r` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `i` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `n` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `e` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `ld` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `pd` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `e` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `y` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `e` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `n` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `n` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `I` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `Md` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `cf` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `e` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `Ef` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `e` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...
- `r` (function) [`static/js/3d-force-graph-1.73.4.min.js:5`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/3d-force-graph-1.73.4.min.js#L5) -- <http://www.w3.org/TR/2008/REC-WCAG20-20081211/#contrast-ratiodef (WCAG Version 2) Analyze the 2 colors and returns...

## static/js/bootstrap-4.5.2.min.js
Depends on: [`cli/show.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/show.py), [`core/text.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text.py)
- `r` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-4.5.2.min.js#L6) -- !
- `i` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-4.5.2.min.js#L6) -- !
- `n` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-4.5.2.min.js#L6) -- !
- `s` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-4.5.2.min.js#L6) -- !
- `d` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-4.5.2.min.js#L6) -- !
- `h` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-4.5.2.min.js#L6) -- !
- `i` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-4.5.2.min.js#L6) -- !

## static/js/bootstrap-5.3.0.bundle.min.js
Depends on: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/assign.py), [`cli/show.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/show.py)
- `n` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `i` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `o` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `a` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `r` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `n` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `i` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `n` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `h` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `M` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !

## static/js/campaign_timeline.js
Depends on: [`lazyown-docker/init.sh`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown-docker/init.sh)
- `byId` (function) [`static/js/campaign_timeline.js:33`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L33)
- `fetchJson` (function) [`static/js/campaign_timeline.js:96`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L96)
- `formatTime` (function) [`static/js/campaign_timeline.js:103`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L103)
- `textNode` (function) [`static/js/campaign_timeline.js:108`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L108)
- `svgNode` (function) [`static/js/campaign_timeline.js:115`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L115)
- `classToken` (function) [`static/js/campaign_timeline.js:123`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L123)
- `fillSelect` (function) [`static/js/campaign_timeline.js:128`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L128)
- `populateFilters` (function) [`static/js/campaign_timeline.js:140`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L140)
- `scheduleRender` (function) [`static/js/campaign_timeline.js:146`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L146)
- `appendEvents` (function) [`static/js/campaign_timeline.js:161`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L161)
- `applyFilters` (function) [`static/js/campaign_timeline.js:186`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L186)
- `buildLanes` (function) [`static/js/campaign_timeline.js:203`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L203)
- `xScale` (function) [`static/js/campaign_timeline.js:220`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L220)
- `renderTimeline` (function) [`static/js/campaign_timeline.js:226`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L226)
- `updatePlayhead` (function) [`static/js/campaign_timeline.js:305`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L305)
- `updateNarrator` (function) [`static/js/campaign_timeline.js:323`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L323)
- `tipLines` (function) [`static/js/campaign_timeline.js:334`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L334)
- `updatePlayheadTip` (function) [`static/js/campaign_timeline.js:343`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L343)
- `setPlayhead` (function) [`static/js/campaign_timeline.js:359`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L359)
- `scheduleDetails` (function) [`static/js/campaign_timeline.js:369`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L369)
- `renderDiff` (function) [`static/js/campaign_timeline.js:388`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L388)
- `loadDiff` (function) [`static/js/campaign_timeline.js:400`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L400)
- `ensureGraph` (function) [`static/js/campaign_timeline.js:413`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L413)
- `renderGraph` (function) [`static/js/campaign_timeline.js:437`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L437)
- `loadGraph` (function) [`static/js/campaign_timeline.js:466`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L466)
- `updateAttackCounts` (function) [`static/js/campaign_timeline.js:479`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L479)
- `renderAttack` (function) [`static/js/campaign_timeline.js:492`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L492)
- `storyLine` (function) [`static/js/campaign_timeline.js:508`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L508)
- `digestFor` (function) [`static/js/campaign_timeline.js:523`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L523)
- `renderStory` (function) [`static/js/campaign_timeline.js:533`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L533)
- `drawerRow` (function) [`static/js/campaign_timeline.js:552`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L552)
- `openDrawer` (function) [`static/js/campaign_timeline.js:563`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L563)
- `closeDrawer` (function) [`static/js/campaign_timeline.js:616`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L616)
- `showToast` (function) [`static/js/campaign_timeline.js:620`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L620)
- `setTimeout` (method) [`static/js/campaign_timeline.js:623`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L623)
- `maybeToast` (function) [`static/js/campaign_timeline.js:628`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L628)
- `tick` (function) [`static/js/campaign_timeline.js:636`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L636)
- `play` (function) [`static/js/campaign_timeline.js:650`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L650)
- `pause` (function) [`static/js/campaign_timeline.js:658`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L658)
- `togglePlay` (function) [`static/js/campaign_timeline.js:667`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L667)
- `connectLive` (function) [`static/js/campaign_timeline.js:672`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L672)
- `disconnectLive` (function) [`static/js/campaign_timeline.js:689`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L689)
- `loadStatus` (function) [`static/js/campaign_timeline.js:696`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L696)
- `loadOracle` (function) [`static/js/campaign_timeline.js:708`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L708)
- `loadManifest` (function) [`static/js/campaign_timeline.js:716`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L716)
- `bind` (function) [`static/js/campaign_timeline.js:726`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L726)
- `init` (function) [`static/js/campaign_timeline.js:762`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/campaign_timeline.js#L762)


Next: [API_p31.md](Agent-API_p31)
