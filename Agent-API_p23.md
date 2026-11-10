# API (page 23 of 28)
Previous: [API_p22.md](Agent-API_p22)

## skills/lazyown_mcp_helpers.py
Imported by: [`modules/c2_surfaces.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/c2_surfaces.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp.py), [`skills/mcp_tools/campaign_sitrep.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/campaign_sitrep.py), [`skills/mcp_tools/evidence_grep.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/evidence_grep.py), [`skills/mcp_tools/run_command.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/run_command.py), [`skills/mcp_tools/run_command_async.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/run_command_async.py), [`skills/mcp_tools/session_diff.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/session_diff.py), [`skills/mcp_tools/session_init.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/session_init.py), [`skills/mcp_tools/target_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/target_context.py), [`skills/mcp_tools/tasks_cleanup.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/tasks_cleanup.py), [`tests/test_mcp_improvements.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_mcp_improvements.py)
- `is_likely_credential` (function) [`skills/lazyown_mcp_helpers.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L37) `def is_likely_credential(value)` -- Score whether a string is plausibly a real credential.
- `evidence_freshness` (function) [`skills/lazyown_mcp_helpers.py:67`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L67) `def evidence_freshness(path, threshold_seconds, now)` -- Return age + stale flag for an evidence file.
- `parse_task_value` (function) [`skills/lazyown_mcp_helpers.py:125`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L125) `def parse_task_value(title)` -- Extract the embedded JSON-ish payload from a task title.
- `audit_tasks` (function) [`skills/lazyown_mcp_helpers.py:165`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L165) `def audit_tasks(tasks, min_confidence)` -- Classify each task as keep/drop with a reason.
- `find_credential_provenance` (function) [`skills/lazyown_mcp_helpers.py:196`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L196) `def find_credential_provenance(value, sessions_dir, csv_name)` -- Locate where a credential was first observed.
- `evidence_grep` (function) [`skills/lazyown_mcp_helpers.py:297`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L297) `def evidence_grep(pattern, sessions_dir, scope, max_matches, max_file_bytes, case_insensitive)` -- Grep through session artefacts.
- `collect_pwntomate_evidence` (function) [`skills/lazyown_mcp_helpers.py:376`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L376) `def collect_pwntomate_evidence(rhost, sessions_dir)` -- List pwntomate output dirs for a target with per-dir freshness.
- `build_target_context` (function) [`skills/lazyown_mcp_helpers.py:414`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L414) `def build_target_context(host, port, sessions_dir, payload, world_model)` -- Aggregate everything known about (host, port) into one structure.
- `preflight_command` (function) [`skills/lazyown_mcp_helpers.py:575`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L575) `def preflight_command(command, payload, sessions_dir)` -- Pre-flight a LazyOwn command without executing it.
- `JobStore.__init__` (method) [`skills/lazyown_mcp_helpers.py:689`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L689) `def __init__(self, max_jobs)`
- `JobStore.submit` (method) [`skills/lazyown_mcp_helpers.py:694`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L694) `def submit(self, command, runner, timeout)` -- Start a runner(command, timeout) in a background thread.
- `JobStore.status` (method) [`skills/lazyown_mcp_helpers.py:727`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L727) `def status(self, job_id)`
- `JobStore.list` (method) [`skills/lazyown_mcp_helpers.py:732`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L732) `def list(self, limit)`
- `take_snapshot` (function) [`skills/lazyown_mcp_helpers.py:747`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L747) `def take_snapshot(sessions_dir, payload, world_model, tasks)` -- Capture a lightweight snapshot of the campaign state.
- `diff_snapshot` (function) [`skills/lazyown_mcp_helpers.py:792`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L792) `def diff_snapshot(sessions_dir, payload, world_model, tasks)` -- Return what changed since the last snapshot.
- `needs_confirmation` (function) [`skills/lazyown_mcp_helpers.py:875`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py#L875) `def needs_confirmation(tool_name, arguments)` -- Return True if tool should require an explicit confirm=True flag.

## skills/lazyown_mcp_opencode.py
Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py), [`modules/backdoor/server.c`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/backdoor/server.c), [`modules/harness.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/harness.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/orchestrator_config.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp.py)
Imported by: [`tests/test_opencode_mcp_harness.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_opencode_mcp_harness.py)
- `list_tools` (function) [`skills/lazyown_mcp_opencode.py:183`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_opencode.py#L183) `def list_tools()` -- Expose the curated subset under short names, keeping original schemas.
- `call_tool` (function) [`skills/lazyown_mcp_opencode.py:203`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_opencode.py#L203) `def call_tool(name, arguments)` -- Proxy the short name to the full LazyOwn MCP handler.
- `main` (function) [`skills/lazyown_mcp_opencode.py:213`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_opencode.py#L213) `def main()`

## skills/lazyown_objective.py
Imported by: [`modules/golden_path.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/golden_path.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_groq_agents.py), [`skills/lazyown_llm.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_llm.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp.py), [`skills/mcp_tools/inject_objective.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/inject_objective.py), [`skills/mcp_tools/next_objective.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/next_objective.py), [`skills/mcp_tools/soul.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/soul.py), [`skills/sessions_watcher.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/sessions_watcher.py), [`skills/tests/test_objectives.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/tests/test_objectives.py), [`tests/test_daemon_loop.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_daemon_loop.py), [`tests/test_golden_path.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_golden_path.py)
- `Objective.sort_key` (method) [`skills/lazyown_objective.py:116`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L116) `def sort_key(self)`
- `ObjectiveStore.__init__` (method) [`skills/lazyown_objective.py:131`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L131) `def __init__(self, path)`
- `ObjectiveStore.cleanup` (method) [`skills/lazyown_objective.py:163`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L163) `def cleanup(self)` -- Expire pending objectives whose TTL has passed.
- `ObjectiveStore.inject` (method) [`skills/lazyown_objective.py:193`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L193) `def inject(self, text, priority, source, context, notes)`
- `ObjectiveStore.complete` (method) [`skills/lazyown_objective.py:243`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L243) `def complete(self, obj_id, notes)`
- `ObjectiveStore.block` (method) [`skills/lazyown_objective.py:246`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L246) `def block(self, obj_id, reason)`
- `ObjectiveStore.skip` (method) [`skills/lazyown_objective.py:249`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L249) `def skip(self, obj_id, reason)`
- `ObjectiveStore.start` (method) [`skills/lazyown_objective.py:252`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L252) `def start(self, obj_id)`
- `ObjectiveStore.next_pending` (method) [`skills/lazyown_objective.py:255`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L255) `def next_pending(self)`
- `ObjectiveStore.list_pending` (method) [`skills/lazyown_objective.py:261`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L261) `def list_pending(self, limit)`
- `ObjectiveStore.list_all` (method) [`skills/lazyown_objective.py:265`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L265) `def list_all(self, status, limit)`
- `ObjectiveStore.summary` (method) [`skills/lazyown_objective.py:271`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L271) `def summary(self)`
- `decompose_goal` (function) [`skills/lazyown_objective.py:296`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L296) `def decompose_goal(goal_text, target)` -- Split a compound goal into discrete verifiable objectives.
- `read_soul` (function) [`skills/lazyown_objective.py:320`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L320) `def read_soul()`
- `write_soul` (function) [`skills/lazyown_objective.py:326`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L326) `def write_soul(content)`
- `current_plan` (function) [`skills/lazyown_objective.py:330`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L330) `def current_plan()`
- `full_context_for_claude` (function) [`skills/lazyown_objective.py:336`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L336) `def full_context_for_claude(target)` -- Return a single dict with everything Claude Code needs to reason about the next objective:  soul + pending...
- `SoulUpdater.__init__` (method) [`skills/lazyown_objective.py:379`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L379) `def __init__(self)`
- `SoulUpdater.update_phase` (method) [`skills/lazyown_objective.py:417`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L417) `def update_phase(self, phase)` -- Update the `Phase:` line inside ## Current Focus.
- `SoulUpdater.update_target` (method) [`skills/lazyown_objective.py:421`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L421) `def update_target(self, target)` -- Update the `Target:` line inside ## Current Focus.
- `SoulUpdater.update_os` (method) [`skills/lazyown_objective.py:425`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L425) `def update_os(self, os_name, target)` -- Record detected operating system for a target.
- `SoulUpdater.update_credentials` (method) [`skills/lazyown_objective.py:432`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L432) `def update_credentials(self, creds)` -- Replace the ## Known Credentials section with discovered credentials.
- `SoulUpdater.update_access` (method) [`skills/lazyown_objective.py:459`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L459) `def update_access(self, level, target, method)` -- Update achieved access level for a target.
- `SoulUpdater.update_vulnerabilities` (method) [`skills/lazyown_objective.py:466`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L466) `def update_vulnerabilities(self, vulns)` -- Replace ## Key Vulnerabilities with the most severe findings.
- `main` (function) [`skills/lazyown_objective.py:485`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_objective.py#L485) `def main()`

## skills/lazyown_parquet_db.py
Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/logging.py), [`modules/atomic_enricher.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/atomic_enricher.py), [`skills/lazyown_policy.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py)
Imported by: [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/mcp_bridge.py), [`modules/ttpscope_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/ttpscope_bridge.py), [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/hive_mind.py), [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_groq_agents.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp.py), [`skills/mcp_tools/parquet_annotate.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/parquet_annotate.py), [`skills/mcp_tools/parquet_query.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/parquet_query.py), [`skills/tests/test_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/tests/test_parquet_db.py), [`skills/update_knowledge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/update_knowledge.py), [`tests/test_core_modules.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_core_modules.py)
- `ParquetDB.__init__` (method) [`skills/lazyown_parquet_db.py:295`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L295) `def __init__(self, lazyown_dir)`
- `ParquetDB.sync` (method) [`skills/lazyown_parquet_db.py:316`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L316) `def sync(self, csv_path)` -- Ingest sessions/LazyOwn_session_report.csv into session_knowledge.parquet.
- `ParquetDB.annotate` (method) [`skills/lazyown_parquet_db.py:405`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L405) `def annotate(self, row_id, success, category, outcome)` -- Patch a row in session_knowledge.parquet by its id.
- `ParquetDB.annotate_rich` (method) [`skills/lazyown_parquet_db.py:434`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L434) `def annotate_rich(self, row_id, output, finding_type, target_service, target_port, campaign_id, success, category...` -- Full annotation after real execution: stores output snippet + all metadata.
- `ParquetDB.query_session` (method) [`skills/lazyown_parquet_db.py:490`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L490) `def query_session(self, phase, target, success_only, limit)` -- Query session_knowledge.parquet.
- `ParquetDB.query_knowledge` (method) [`skills/lazyown_parquet_db.py:526`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L526) `def query_knowledge(self, keyword, parquet_name, columns, limit)` -- Search for keyword across one or all parquets in parquets/.
- `ParquetDB.query_atomic` (method) [`skills/lazyown_parquet_db.py:578`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L578) `def query_atomic(self, keyword, mitre_id, platform, scope, has_prereqs, complexity, limit, include_command)` -- Structured query over the enriched Atomic Red Team catalogue (parquets/techniques_enriched.parquet).
- `ParquetDB.context_for_phase` (method) [`skills/lazyown_parquet_db.py:632`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L632) `def context_for_phase(self, phase, target, limit)` -- Return a rich context dict for MCP reasoning:
- `ParquetDB.stats` (method) [`skills/lazyown_parquet_db.py:731`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L731) `def stats(self)`
- `ParquetDB.list_parquets` (method) [`skills/lazyown_parquet_db.py:745`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L745) `def list_parquets(self)`
- `ParquetDB.train_classifier` (method) [`skills/lazyown_parquet_db.py:750`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L750) `def train_classifier(self, min_rows)` -- Train a lightweight RandomForest classifier on session_knowledge.parquet.
- `ParquetDB.predict_success` (method) [`skills/lazyown_parquet_db.py:845`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L845) `def predict_success(self, command, category)` -- Use the trained classifier to estimate probability of success.
- `verify_model_integrity` (function) [`skills/lazyown_parquet_db.py:894`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L894) `def verify_model_integrity(model_path, encoder_path, hash_path)` -- Verify SHA256 integrity of classifier model and encoder files.
- `get_pdb` (function) [`skills/lazyown_parquet_db.py:950`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L950) `def get_pdb(lazyown_dir)`
- `main` (function) [`skills/lazyown_parquet_db.py:963`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py#L963) `def main()`

## skills/lazyown_permissions.py
Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/enum.py)
Imported by: [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp.py), [`skills/tests/test_harness_e2e.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/tests/test_harness_e2e.py)
- `PermissionRule.to_dict` (method) [`skills/lazyown_permissions.py:36`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_permissions.py#L36) `def to_dict(self)`
- `PermissionSystem.__init__` (method) [`skills/lazyown_permissions.py:103`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_permissions.py#L103) `def __init__(self, sessions_dir)`
- `PermissionSystem.add_rule` (method) [`skills/lazyown_permissions.py:145`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_permissions.py#L145) `def add_rule(self, tool_pattern, action, condition, description)`
- `PermissionSystem.remove_rule` (method) [`skills/lazyown_permissions.py:151`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_permissions.py#L151) `def remove_rule(self, tool_pattern, action)`
- `PermissionSystem.set_mode` (method) [`skills/lazyown_permissions.py:157`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_permissions.py#L157) `def set_mode(self, mode)`
- `PermissionSystem.list_rules` (method) [`skills/lazyown_permissions.py:162`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_permissions.py#L162) `def list_rules(self)`
- `PermissionSystem.evaluate` (method) [`skills/lazyown_permissions.py:167`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_permissions.py#L167) `def evaluate(self, tool_name, arguments)` -- Returns (decision, reason). decision: "allow" | "deny" | "ask"
- `PermissionSystem.metrics` (method) [`skills/lazyown_permissions.py:237`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_permissions.py#L237) `def metrics(self)` -- Aggregate audit log into per-decision and per-tool counts.
- `PermissionSystem.status_text` (method) [`skills/lazyown_permissions.py:279`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_permissions.py#L279) `def status_text(self)`

## skills/lazyown_policy.py
Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/commands/enum.py), [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/logging.py), [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/detection_oracle.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/logging_config.py)
Imported by: [`cli/recommendation_signals.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/recommendation_signals.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_loop.py), [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/unified_dashboard.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp.py), [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_parquet_db.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/swan_agent.py), [`tests/test_engage_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_engage_orchestrator.py), [`tests/test_moe_rl_swan.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_moe_rl_swan.py), [`tests/test_scope_bound_auto_gate.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_scope_bound_auto_gate.py)
- `Config.default` (method) [`skills/lazyown_policy.py:82`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L82) `def default(cls)` -- Construct configuration anchored to this file's repository root.
- `Config.ollama_url` (method) [`skills/lazyown_policy.py:123`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L123) `def ollama_url(self)` -- Full URL for the Ollama generate endpoint.
- `infer_category` (function) [`skills/lazyown_policy.py:267`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L267) `def infer_category(command, args)` -- Return the ActionCategory best matching the command and its arguments.
- `ClassificationResult.unknown` (method) [`skills/lazyown_policy.py:317`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L317) `def unknown(cls, tier)` -- Produce a result indicating the tier could not classify.
- `EpisodeRecord.to_dict` (method) [`skills/lazyown_policy.py:357`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L357) `def to_dict(self)` -- Serialise to a plain dict suitable for JSON encoding.
- `EpisodeRecord.from_dict` (method) [`skills/lazyown_policy.py:362`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L362) `def from_dict(cls, d)` -- Deserialise from a dict produced by to_dict.
- `IOutputClassifier.classify` (method) [`skills/lazyown_policy.py:376`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L376) `def classify(self, command, args, output, exit_code)` -- Classify the outcome of one command execution.
- `ExitCodeClassifier.classify` (method) [`skills/lazyown_policy.py:401`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L401) `def classify(self, command, args, output, exit_code)` -- Return a low-confidence result based solely on the exit code.
- `HeuristicClassifier.classify` (method) [`skills/lazyown_policy.py:444`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L444) `def classify(self, command, args, output, exit_code)` -- Scan output for known success or failure signatures.
- `_OllamaClassifierBase.__init__` (method) [`skills/lazyown_policy.py:496`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L496) `def __init__(self, cfg, model, tier_name)`
- `_OllamaClassifierBase.classify` (method) [`skills/lazyown_policy.py:570`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L570) `def classify(self, command, args, output, exit_code)` -- Send the command context to Ollama and parse the JSON reply.
- `OllamaSmallClassifier.__init__` (method) [`skills/lazyown_policy.py:591`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L591) `def __init__(self, cfg)`
- `OllamaLargeClassifier.__init__` (method) [`skills/lazyown_policy.py:601`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L601) `def __init__(self, cfg)`
- `UserInteractiveClassifier.classify` (method) [`skills/lazyown_policy.py:616`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L616) `def classify(self, command, args, output, exit_code)` -- Prompt the operator and return their authoritative verdict.
- `CascadeClassifier.__init__` (method) [`skills/lazyown_policy.py:666`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L666) `def __init__(self, cfg, interactive)`
- `CascadeClassifier.classify` (method) [`skills/lazyown_policy.py:677`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L677) `def classify(self, command, args, output, exit_code)` -- Return the first sufficiently confident result, or the best available.
- `DetectionRiskAssessor.__init__` (method) [`skills/lazyown_policy.py:715`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L715) `def __init__(self)`
- `DetectionRiskAssessor.assess_probability` (method) [`skills/lazyown_policy.py:733`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L733) `def assess_probability(self, command, args, category)` -- Return detection probability in [0.0, 1.0].
- `DetectionRiskAssessor.is_high_risk` (method) [`skills/lazyown_policy.py:746`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L746) `def is_high_risk(self, command, args, category)` -- Return True when detection probability meets or exceeds the threshold.
- `RewardCalculator.__init__` (method) [`skills/lazyown_policy.py:773`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L773) `def __init__(self, cfg, risk_assessor)`
- `RewardCalculator.calculate` (method) [`skills/lazyown_policy.py:783`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L783) `def calculate(self, category, outcome)` -- Return the reward integer for the given (category, outcome) pair.
- `RewardCalculator.calculate_with_detection` (method) [`skills/lazyown_policy.py:798`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L798) `def calculate_with_detection(self, category, outcome, command, args)` -- Return (reward, detection_probability) for the given execution.
- `CSVSessionReader.__init__` (method) [`skills/lazyown_policy.py:850`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L850) `def __init__(self, cfg)`
- `CSVSessionReader.read` (method) [`skills/lazyown_policy.py:855`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L855) `def read(self)` -- Parse the CSV and return all classifiable rows as StepRecord instances.
- `IEpisodeStore.append_step` (method) [`skills/lazyown_policy.py:903`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L903) `def append_step(self, step)` -- Add a step to the episode for its target, creating the episode if needed.
- `IEpisodeStore.load_all` (method) [`skills/lazyown_policy.py:907`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L907) `def load_all(self)` -- Load every stored episode.
- `IEpisodeStore.get_episode` (method) [`skills/lazyown_policy.py:911`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L911) `def get_episode(self, target)` -- Return the episode for the given target, or None.
- `JSONLEpisodeStore.__init__` (method) [`skills/lazyown_policy.py:923`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L923) `def __init__(self, cfg)`
- `JSONLEpisodeStore.append_step` (method) [`skills/lazyown_policy.py:927`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L927) `def append_step(self, step)` -- Upsert the step into its target's episode and persist.
- `JSONLEpisodeStore.load_all` (method) [`skills/lazyown_policy.py:947`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L947) `def load_all(self)` -- Deserialise all episodes from the .jsonl file.
- `JSONLEpisodeStore.get_episode` (method) [`skills/lazyown_policy.py:963`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L963) `def get_episode(self, target)` -- Return the episode for target, or None if not found.
- `TransitionTable.__init__` (method) [`skills/lazyown_policy.py:987`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L987) `def __init__(self, cfg)`
- `TransitionTable.record` (method) [`skills/lazyown_policy.py:993`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L993) `def record(self, from_state, to_category, outcome)` -- Increment the counter for the given transition and persist.
- `TransitionTable.query` (method) [`skills/lazyown_policy.py:1003`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1003) `def query(self, from_state)` -- Return (next_category, success_rate, total_count) tuples for the given from_state, filtered by min_transition_count...
- `PolicyEngine.__init__` (method) [`skills/lazyown_policy.py:1107`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1107) `def __init__(self, cfg, transitions)`
- `PolicyEngine.recommend` (method) [`skills/lazyown_policy.py:1111`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1111) `def recommend(self, recent_steps)` -- Return up to top_k dicts with keys: category, reason, confidence, source.
- `SessionClassificationPipeline.__init__` (method) [`skills/lazyown_policy.py:1202`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1202) `def __init__(self, cfg, interactive)`
- `SessionClassificationPipeline.process` (method) [`skills/lazyown_policy.py:1210`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1210) `def process(self, target, command, args, output, exit_code, timestamp)` -- Classify, reward, store, and return a StepRecord for the given execution.
- `PolicyAdvisor.__init__` (method) [`skills/lazyown_policy.py:1267`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1267) `def __init__(self, cfg)`
- `PolicyAdvisor.advise` (method) [`skills/lazyown_policy.py:1272`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1272) `def advise(self, target)` -- Return the policy engine's recommendations for the given target.
- `PolicyAdvisor.episode_summary` (method) [`skills/lazyown_policy.py:1277`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1277) `def episode_summary(self, target)` -- Return a high-level summary dict for the target's episode.
- `LazyOwnPolicyIntegration.__init__` (method) [`skills/lazyown_policy.py:1302`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1302) `def __init__(self, cfg)`
- `LazyOwnPolicyIntegration.on_command_complete` (method) [`skills/lazyown_policy.py:1307`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1307) `def on_command_complete(self, target, command, args, output, exit_code)` -- Classify a completed command and record it in the episode store.
- `LazyOwnPolicyIntegration.get_recommendations` (method) [`skills/lazyown_policy.py:1318`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1318) `def get_recommendations(self, target)` -- Return ranked next-action recommendations for the target.
- `ApprovalOutcome.is_approved` (method) [`skills/lazyown_policy.py:1365`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1365) `def is_approved(self)` -- True when the gate authorised execution.
- `ApprovalOutcome.is_denied` (method) [`skills/lazyown_policy.py:1370`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1370) `def is_denied(self)` -- True when the gate denied execution.
- `IApprovalSink.announce` (method) [`skills/lazyown_policy.py:1384`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1384) `def announce(self, request)` -- Publish the request so operators can see and resolve it.
- `IApprovalSink.resolution_for` (method) [`skills/lazyown_policy.py:1388`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1388) `def resolution_for(self, approval_id)` -- Return the latest resolution for the request or None if pending.
- `FileApprovalSink.__init__` (method) [`skills/lazyown_policy.py:1400`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1400) `def __init__(self, sessions_dir)`
- `FileApprovalSink.path` (method) [`skills/lazyown_policy.py:1405`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1405) `def path(self)` -- Absolute path of the underlying JSONL file.
- `FileApprovalSink.announce` (method) [`skills/lazyown_policy.py:1409`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1409) `def announce(self, request)`
- `FileApprovalSink.resolution_for` (method) [`skills/lazyown_policy.py:1426`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1426) `def resolution_for(self, approval_id)`
- `BroadcastApprovalSink.__init__` (method) [`skills/lazyown_policy.py:1463`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1463) `def __init__(self, narrator, file_sink)`
- `BroadcastApprovalSink.announce` (method) [`skills/lazyown_policy.py:1471`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1471) `def announce(self, request)`
- `BroadcastApprovalSink.resolution_for` (method) [`skills/lazyown_policy.py:1499`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1499) `def resolution_for(self, approval_id)`
- `StdinApprovalSink.__init__` (method) [`skills/lazyown_policy.py:1513`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1513) `def __init__(self, stream)`
- `StdinApprovalSink.announce` (method) [`skills/lazyown_policy.py:1523`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1523) `def announce(self, request)`
- `StdinApprovalSink.resolution_for` (method) [`skills/lazyown_policy.py:1552`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1552) `def resolution_for(self, approval_id)`
- `CompositeApprovalSink.__init__` (method) [`skills/lazyown_policy.py:1564`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1564) `def __init__(self, sinks)`
- `CompositeApprovalSink.announce` (method) [`skills/lazyown_policy.py:1569`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1569) `def announce(self, request)`
- `CompositeApprovalSink.resolution_for` (method) [`skills/lazyown_policy.py:1576`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1576) `def resolution_for(self, approval_id)`
- `ApprovalGate.__init__` (method) [`skills/lazyown_policy.py:1634`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1634) `def __init__(self, sink, payload_path, poll_interval_s, poll_timeout_s, sleep_fn)`
- `ApprovalGate.request` (method) [`skills/lazyown_policy.py:1667`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1667) `def request(self, target, phase, command, reason)` -- Return an ApprovalOutcome for the proposed execution.
- `ScopeBoundAutoGate.__init__` (method) [`skills/lazyown_policy.py:1850`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1850) `def __init__(self, payload_path, in_scope_fn)`
- `ScopeBoundAutoGate.request` (method) [`skills/lazyown_policy.py:1866`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1866) `def request(self, target, phase, command, reason)` -- Return an ApprovalOutcome without ever prompting a human.
- `HistoryBootstrapper.__init__` (method) [`skills/lazyown_policy.py:1928`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1928) `def __init__(self, cfg)`
- `HistoryBootstrapper.run` (method) [`skills/lazyown_policy.py:1934`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L1934) `def run(self)` -- Process all CSV rows and return the total number of steps indexed.
- `main` (function) [`skills/lazyown_policy.py:2036`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_policy.py#L2036) `def main()` -- Parse CLI arguments and dispatch to the appropriate command handler.

## skills/lazyown_session.py
Depends on: [`skills/lazyown_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_context.py)
Imported by: [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp.py), [`skills/mcp_tools/session_resume.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/session_resume.py), [`skills/mcp_tools/subagent_run.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/subagent_run.py), [`skills/tests/test_harness_e2e.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/tests/test_harness_e2e.py)
- `SessionTranscript.__init__` (method) [`skills/lazyown_session.py:82`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py#L82) `def __init__(self, sessions_dir, session_id)`
- `SessionTranscript.append` (method) [`skills/lazyown_session.py:106`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py#L106) `def append(self, event_type, data)` -- Append a single event.
- `SessionTranscript.get_recent` (method) [`skills/lazyown_session.py:143`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py#L143) `def get_recent(self, n)` -- Return the last n events.
- `SessionTranscript.get_all` (method) [`skills/lazyown_session.py:161`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py#L161) `def get_all(self)`
- `SessionTranscript.count` (method) [`skills/lazyown_session.py:164`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py#L164) `def count(self)`
- `SessionTranscript.maybe_auto_compact` (method) [`skills/lazyown_session.py:174`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py#L174) `def maybe_auto_compact(self, threshold)` -- If event count since the last compact_boundary exceeds threshold, generate a template summary of those events and...
- `SessionTranscript.add_compact_boundary` (method) [`skills/lazyown_session.py:209`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py#L209) `def add_compact_boundary(self, summary, preserved_uuids)` -- Mark a compaction point.
- `SessionTranscript.fork` (method) [`skills/lazyown_session.py:227`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py#L227) `def fork(self, new_id)` -- Create a new transcript forked from this one.
- `SessionTranscript.status_text` (method) [`skills/lazyown_session.py:257`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py#L257) `def status_text(self)`
- `get_transcript` (function) [`skills/lazyown_session.py:281`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py#L281) `def get_transcript(sessions_dir, session_id)` -- Return the active transcript singleton.
- `reset_transcript` (function) [`skills/lazyown_session.py:294`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_session.py#L294) `def reset_transcript(sessions_dir, session_id)` -- Force a new transcript (e.g., after fork or session reset).

## skills/mcp_generated_tools.py
- `get_generated_tool_definitions` (function) [`skills/mcp_generated_tools.py:659`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_generated_tools.py#L659) `def get_generated_tool_definitions()` -- Return list[types.Tool] entries for all generated tools.
- `register_all_generated_handlers` (function) [`skills/mcp_generated_tools.py:684`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_generated_tools.py#L684) `def register_all_generated_handlers(register_handler_fn, make_text_fn, run_lazyown_cmd_fn)` -- Register every generated handler via *register_handler_fn*.

## skills/mcp_lazy.py
Imported by: [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp.py), [`tests/test_mcp_lazy.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/tests/test_mcp_lazy.py)
- `ensure_optional` (function) [`skills/mcp_lazy.py:18`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_lazy.py#L18) `def ensure_optional(namespace, flag, loader)` -- Return the cached flag or run ``loader`` once to compute it.

## skills/mcp_tool_generator.py
- `load_command_index` (function) [`skills/mcp_tool_generator.py:29`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tool_generator.py#L29) `def load_command_index()`
- `extract_commands` (function) [`skills/mcp_tool_generator.py:34`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tool_generator.py#L34) `def extract_commands(index)` -- Return {command_name: summary} for all unique non-duplicate commands.
- `extract_existing_handlers` (function) [`skills/mcp_tool_generator.py:55`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tool_generator.py#L55) `def extract_existing_handlers()` -- Parse lazyown_mcp.py for all defined MCP tool names.
- `sanitize_description` (function) [`skills/mcp_tool_generator.py:72`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tool_generator.py#L72) `def sanitize_description(summary, max_len)` -- Truncate and clean a command summary for use as a tool description.
- `sanitize_docstring` (function) [`skills/mcp_tool_generator.py:85`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tool_generator.py#L85) `def sanitize_docstring(text)` -- Escape backslashes and quotes for triple-quoted docstrings.
- `generate_module` (function) [`skills/mcp_tool_generator.py:106`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tool_generator.py#L106) `def generate_module(commands, existing_handlers, limit)` -- Build the complete Python source for mcp_generated_tools.py.
- `verify_coverage` (function) [`skills/mcp_tool_generator.py:203`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tool_generator.py#L203) `def verify_coverage(commands, existing_handlers)` -- Compare indexed commands against existing MCP tool coverage.
- `main` (function) [`skills/mcp_tool_generator.py:220`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tool_generator.py#L220) `def main()`

## skills/mcp_tools/__init__.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
Imported by: [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp.py)
- `iter_tool_modules` (function) [`skills/mcp_tools/__init__.py:30`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/__init__.py#L30) `def iter_tool_modules()` -- Yield every discovered tool module exposing ``TOOL`` and ``handle``.
- `iter_schemas` (function) [`skills/mcp_tools/__init__.py:51`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/__init__.py#L51) `def iter_schemas()` -- Yield the ``types.Tool`` schema of every discovered tool module.
- `register_handlers` (function) [`skills/mcp_tools/__init__.py:57`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/__init__.py#L57) `def register_handlers(handlers, ctx)` -- Bind each discovered tool's handler into the shared dispatch table.

## skills/mcp_tools/aci_plan.py
Depends on: [`skills/aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/aci_plan.py:63`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/aci_plan.py#L63) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_aci_plan MCP tool.

## skills/mcp_tools/aci_replan.py
Depends on: [`skills/aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/aci_replan.py:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/aci_replan.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_aci_replan MCP tool.

## skills/mcp_tools/aci_status.py
Depends on: [`skills/aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/aci_planner.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/aci_status.py:26`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/aci_status.py#L26) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_aci_status MCP tool.

## skills/mcp_tools/ack_event.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/event_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/ack_event.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/ack_event.py#L28) `def handle(arguments, tool_name, ctx)` -- Acknowledge one event by id, reporting whether it was found.

## skills/mcp_tools/add_rule.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/event_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/add_rule.py:41`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/add_rule.py#L41) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_add_rule MCP tool.

## skills/mcp_tools/add_target.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/add_target.py:48`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/add_target.py#L48) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_add_target MCP tool.

## skills/mcp_tools/agent_result.py
Depends on: [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/mcp_agent_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/agent_result.py:31`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/agent_result.py#L31) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_agent_result MCP tool.

## skills/mcp_tools/agent_status.py
Depends on: [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/mcp_agent_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/agent_status.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/agent_status.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_agent_status MCP tool.

## skills/mcp_tools/apt_chain.py
Depends on: [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/chain_registry.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/apt_chain.py:93`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/apt_chain.py#L93) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_apt_chain MCP tool.

## skills/mcp_tools/atomic_clean.py
Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/atomic_exploit_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/atomic_clean.py:45`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/atomic_clean.py#L45) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_atomic_clean MCP tool.

## skills/mcp_tools/atomic_resolve.py
Depends on: [`modules/atomic_enricher.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/atomic_enricher.py), [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/atomic_resolver.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/atomic_resolve.py:49`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/atomic_resolve.py#L49) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_atomic_resolve MCP tool.

## skills/mcp_tools/atomic_search.py
Depends on: [`modules/atomic_enricher.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/atomic_enricher.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/atomic_search.py:74`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/atomic_search.py#L74) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_atomic_search MCP tool.

## skills/mcp_tools/atomic_shell.py
Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/atomic_exploit_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/atomic_shell.py:34`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/atomic_shell.py#L34) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_atomic_shell MCP tool.

## skills/mcp_tools/auto_loop.py
Depends on: [`modules/lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_engine.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_runner.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/auto_loop.py:48`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/auto_loop.py#L48) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_auto_loop MCP tool.

## skills/mcp_tools/auto_populate.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/auto_populate.py:39`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/auto_populate.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_auto_populate MCP tool.

## skills/mcp_tools/auto_pwn.py
Depends on: [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/autonomous_exploit_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/auto_pwn.py:47`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/auto_pwn.py#L47) `def handle(arguments, tool_name, ctx)` -- Run the full auto-pwn chain and return results with a summary.

## skills/mcp_tools/autonomous_events.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/autonomous_events.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/autonomous_events.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_autonomous_events MCP tool.

## skills/mcp_tools/autonomous_inject.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/autonomous_inject.py:34`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/autonomous_inject.py#L34) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_autonomous_inject MCP tool.

## skills/mcp_tools/autonomous_replay.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/autonomous_replay.py:53`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/autonomous_replay.py#L53) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_autonomous_replay MCP tool.

## skills/mcp_tools/autonomous_start.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/autonomous_start.py:40`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/autonomous_start.py#L40) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_autonomous_start MCP tool.

## skills/mcp_tools/autonomous_status.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/autonomous_status.py:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/autonomous_status.py#L21) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_autonomous_status MCP tool.

## skills/mcp_tools/autonomous_stop.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/autonomous_stop.py:18`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/autonomous_stop.py#L18) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_autonomous_stop MCP tool.

## skills/mcp_tools/bridge_suggest.py
Depends on: [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazyown_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/bridge_suggest.py:104`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/bridge_suggest.py#L104) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_bridge_suggest MCP tool.

## skills/mcp_tools/c2_adversary.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_adversary.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/c2_adversary.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_adversary MCP tool.

## skills/mcp_tools/c2_command.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_command.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/c2_command.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_command MCP tool.

## skills/mcp_tools/c2_notes.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_notes.py:38`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/c2_notes.py#L38) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_notes MCP tool.

## skills/mcp_tools/c2_profile.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_profile.py:39`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/c2_profile.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_profile MCP tool.

## skills/mcp_tools/c2_redop.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_redop.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/c2_redop.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_redop MCP tool.

## skills/mcp_tools/c2_script.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_script.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/c2_script.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_script MCP tool.

## skills/mcp_tools/c2_search_agent.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_search_agent.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/c2_search_agent.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_search_agent MCP tool.

## skills/mcp_tools/c2_status.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_status.py:20`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/c2_status.py#L20) `def handle(arguments, tool_name, ctx)` -- Query the C2 dashboard endpoint and return its JSON.

## skills/mcp_tools/c2_vuln_analysis.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_vuln_analysis.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/c2_vuln_analysis.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_vuln_analysis MCP tool.

## skills/mcp_tools/campaign.py
Depends on: [`skills/lazyown_campaign.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_campaign.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/campaign.py:46`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/campaign.py#L46) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_campaign MCP tool.

## skills/mcp_tools/campaign_lessons.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/campaign_lessons.py:39`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/campaign_lessons.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_campaign_lessons MCP tool.

## skills/mcp_tools/campaign_sitrep.py
Depends on: [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/killchain.py), [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/campaign_sitrep.py:46`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/campaign_sitrep.py#L46) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_campaign_sitrep MCP tool.

## skills/mcp_tools/campaign_tasks.py
Depends on: [`modules/session_reader.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/session_reader.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/campaign_tasks.py:66`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/campaign_tasks.py#L66) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_campaign_tasks MCP tool.

## skills/mcp_tools/claudemd.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/claudemd.py:43`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/claudemd.py#L43) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_claudemd MCP tool.

## skills/mcp_tools/collab_publish.py
Depends on: [`modules/collab_bp.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/collab_bp.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/collab_publish.py:41`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/collab_publish.py#L41) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_collab_publish MCP tool.

## skills/mcp_tools/command_help.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/command_help.py:31`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/command_help.py#L31) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_command_help MCP tool.

## skills/mcp_tools/command_next.py
Depends on: [`cli/command_chain.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/command_chain.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/command_next.py:45`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/command_next.py#L45) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_command_next MCP tool.

## skills/mcp_tools/command_prev.py
Depends on: [`cli/command_chain.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/cli/command_chain.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/command_prev.py:31`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/command_prev.py#L31) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_command_prev MCP tool.

## skills/mcp_tools/create_addon.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/create_addon.py:115`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/create_addon.py#L115) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_create_addon MCP tool.

## skills/mcp_tools/create_param.py
Depends on: [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/param_registry.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/create_param.py:47`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/create_param.py#L47) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_create_param MCP tool.

## skills/mcp_tools/create_tool.py
Depends on: [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_facts.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/create_tool.py:55`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/create_tool.py#L55) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_create_tool MCP tool.

## skills/mcp_tools/credentials.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/credentials.py:32`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/credentials.py#L32) `def handle(arguments, tool_name, ctx)` -- Collect, dedupe and format credentials from all session sources.

## skills/mcp_tools/cron_schedule.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/cron_schedule.py:55`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/cron_schedule.py#L55) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_cron_schedule MCP tool.

## skills/mcp_tools/cve_search.py
Depends on: [`modules/cve_matcher.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/cve_matcher.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/cve_search.py:42`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/cve_search.py#L42) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_cve_search MCP tool.

## skills/mcp_tools/daemon.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon.py:34`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/daemon.py#L34) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon MCP tool.

## skills/mcp_tools/daemon_approve.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_approve.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/daemon_approve.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_approve MCP tool.

## skills/mcp_tools/daemon_focus.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_focus.py:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/daemon_focus.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_focus MCP tool.

## skills/mcp_tools/daemon_mode.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_mode.py:33`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/daemon_mode.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_mode MCP tool.

## skills/mcp_tools/daemon_pause.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_pause.py:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/daemon_pause.py#L21) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_pause MCP tool.

## skills/mcp_tools/daemon_resume.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_resume.py:20`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/daemon_resume.py#L20) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_resume MCP tool.

## skills/mcp_tools/daemon_status.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_status.py:22`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/daemon_status.py#L22) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_status MCP tool.

## skills/mcp_tools/daemon_veto.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_veto.py:37`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/daemon_veto.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_veto MCP tool.

## skills/mcp_tools/dashboard_snapshot.py
Depends on: [`modules/dashboard_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/dashboard_engine.py), [`modules/exploit_recommender.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/exploit_recommender.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/dashboard_snapshot.py:28`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/dashboard_snapshot.py#L28) `def handle(arguments, tool_name, ctx)` -- Build and persist a dashboard snapshot, returning map and topology.

## skills/mcp_tools/db.py
Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/db.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/db.py:62`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/db.py#L62) `def handle(arguments, tool_name, ctx)` -- Dispatch one SQLite campaign-database operation and return its result.

## skills/mcp_tools/delete_param.py
Depends on: [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/param_registry.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/delete_param.py:26`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/delete_param.py#L26) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_delete_param MCP tool.

## skills/mcp_tools/deploy_beacon.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/deploy_beacon.py:40`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/deploy_beacon.py#L40) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_deploy_beacon MCP tool.

## skills/mcp_tools/discover_commands.py
Depends on: [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazyown_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/discover_commands.py:52`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/discover_commands.py#L52) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_discover_commands MCP tool.

## skills/mcp_tools/engage_approve.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/engage_approve.py:40`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/engage_approve.py#L40) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_engage_approve MCP tool.

## skills/mcp_tools/engage_list_pending.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/engage_list_pending.py:21`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/engage_list_pending.py#L21) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_engage_list_pending MCP tool.

## skills/mcp_tools/engage_status.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/engage_status.py:31`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/engage_status.py#L31) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_engage_status MCP tool.

## skills/mcp_tools/engage_target.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/engage_target.py:57`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/engage_target.py#L57) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_engage_target MCP tool.

## skills/mcp_tools/eval_quality.py
Depends on: [`modules/llm_evaluator.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/llm_evaluator.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/eval_quality.py:38`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/eval_quality.py#L38) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_eval_quality MCP tool.

## skills/mcp_tools/evasion_generate.py
Depends on: [`modules/evasion_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/evasion_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/evasion_generate.py:36`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/evasion_generate.py#L36) `def handle(arguments, tool_name, ctx)` -- Generate an evasion profile for the requested OS family as JSON.

## skills/mcp_tools/evasion_rotate.py
Depends on: [`modules/evasion_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/evasion_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/evasion_rotate.py:27`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/evasion_rotate.py#L27) `def handle(arguments, tool_name, ctx)` -- Rotate the active evasion profile and return it as JSON.

## skills/mcp_tools/evidence_grep.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/evidence_grep.py:47`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/evidence_grep.py#L47) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_evidence_grep MCP tool.

## skills/mcp_tools/exploit_chain.py
Depends on: [`modules/ai_exploit_chain.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/ai_exploit_chain.py), [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/autonomous_exploit_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/exploit_chain.py:41`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/exploit_chain.py#L41) `def handle(arguments, tool_name, ctx)` -- Build and run an adaptive exploit chain, returning plan and results.

## skills/mcp_tools/exploit_recommend.py
Depends on: [`modules/exploit_recommender.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/exploit_recommender.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/world_model.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/exploit_recommend.py:44`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/exploit_recommend.py#L44) `def handle(arguments, tool_name, ctx)` -- Rank exploit matches for discovered services and return them as JSON.

## skills/mcp_tools/exploitgym_list.py
Depends on: [`modules/exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/exploitgym_gym.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/exploitgym_list.py:39`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/exploitgym_list.py#L39) `def handle(arguments, tool_name, ctx)` -- List ExploitGym tasks, optionally filtered by domain.

## skills/mcp_tools/exploitgym_run.py
Depends on: [`modules/exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/exploitgym_gym.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/exploitgym_run.py:48`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/exploitgym_run.py#L48) `def handle(arguments, tool_name, ctx)` -- Run the agent against an ExploitGym task (containerised only).

## skills/mcp_tools/exploitgym_score.py
Depends on: [`modules/exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/exploitgym_gym.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/exploitgym_score.py:41`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/exploitgym_score.py#L41) `def handle(arguments, tool_name, ctx)` -- Award Red Team Gym ELO for an ExploitGym task outcome.

## skills/mcp_tools/exploitgym_status.py
Depends on: [`modules/exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/exploitgym_gym.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/exploitgym_status.py:26`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/exploitgym_status.py#L26) `def handle(arguments, tool_name, ctx)` -- Report ExploitGym harness readiness without installing anything.


Next: [API_p24.md](Agent-API_p24)
