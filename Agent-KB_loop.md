# Subsystem: loop (page 1 of 6)
Pages: [KB_loop.md](Agent-KB_loop), [KB_loop_p2.md](Agent-KB_loop_p2), [KB_loop_p3.md](Agent-KB_loop_p3), [KB_loop_p4.md](Agent-KB_loop_p4), [KB_loop_p5.md](Agent-KB_loop_p5), [KB_loop_p6.md](Agent-KB_loop_p6)

## modules/loop/__init__.py
- Layer: utility
- Language: py
- Depends on: [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_goals.py), [`modules/loop/engine_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_proxy.py), [`modules/loop/engine_reporting.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_reporting.py), [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_tasks.py), [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_verdict.py), [`modules/loop/triage_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/triage_scheduler.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`modules/loop/worker_execution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_execution.py), [`modules/loop/worker_gating.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_gating.py), [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_lazymode.py), [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_memory.py)
- Imported by: [`cli/commands/apt_distil.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/apt_distil.py), [`cli/commands/command_and_control.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/command_and_control.py), [`cli/commands/lazyops.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyops.py), [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/dashboard_tui.py), [`cli/orchestrator_assets_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/orchestrator_assets_config.py), [`lazyc2/blueprints/configurator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/configurator.py), [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_console.py), [`lazygui/services/backend.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazygui/services/backend.py), [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/agent_runner.py), [`modules/apt_distil/epochs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/epochs.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_loop.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_handoff.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/loop/action_tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/action_tools.py), [`modules/loop/chain_perceptor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/chain_perceptor.py), [`modules/loop/codemode_lessons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/codemode_lessons.py), [`modules/loop/configurator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/configurator.py), [`modules/loop/context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/context.py), [`modules/loop/coverage_frontier.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/coverage_frontier.py), [`modules/loop/coverage_ledger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/coverage_ledger.py), [`modules/loop/dreamer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/dreamer.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py), [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/event_store.py), [`modules/loop/finding_service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_service.py), [`modules/loop/goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/goal_agent.py), [`modules/loop/harness_prompts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/harness_prompts.py), [`modules/loop/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_pool.py), [`modules/loop/passive_signals.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/passive_signals.py), [`modules/loop/planner_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_agent.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`modules/loop/planner_progress.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_progress.py), [`modules/loop/scan_ingest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/scan_ingest.py), [`modules/loop/service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/service.py), [`modules/loop/task_brief.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_brief.py), [`modules/loop/task_outcome.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_outcome.py), [`modules/loop/task_records.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_records.py), [`modules/loop/tool_protocol.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tool_protocol.py), [`modules/loop/tool_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tool_registry.py), [`modules/loop/worker_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agent.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_lazymode.py), [`modules/selection/skill_pack.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/skill_pack.py), [`modules/sidequest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/sidequest.py), [`modules/ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ss_cve_context.py), [`poc_tui/app.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/poc_tui/app.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/conftest.py), [`tests/test_asset_gate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_asset_gate.py), [`tests/test_beacon_lateral.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_lateral.py), [`tests/test_beacon_pivot.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_beacon_pivot.py), [`tests/test_bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_bloodhound_ingest.py), [`tests/test_c2_loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_loop_console.py), [`tests/test_campaign_retrieval.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_campaign_retrieval.py), [`tests/test_chain_family.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_chain_family.py), [`tests/test_dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_dashboard_tui.py), [`tests/test_evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_evidence_store.py), [`tests/test_exploration_graph_concurrency.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_exploration_graph_concurrency.py), [`tests/test_fact_gated_todolist.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_fact_gated_todolist.py), [`tests/test_failure_memory_veto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_failure_memory_veto.py), [`tests/test_finding_integrity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_finding_integrity.py), [`tests/test_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_guardrails.py), [`tests/test_lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_agent.py), [`tests/test_lazy_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_engine.py), [`tests/test_lazy_evidence.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_evidence.py), [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_loop.py), [`tests/test_lazy_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_orchestrator.py), [`tests/test_lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_proxy.py), [`tests/test_lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_runner.py), [`tests/test_lazy_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_scope.py), [`tests/test_lazy_streaming.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_streaming.py), [`tests/test_lazy_taint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_taint.py), [`tests/test_lazy_worker_safety.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_worker_safety.py), [`tests/test_llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_llm_orchestrator.py), [`tests/test_loop_action_spec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_action_spec.py), [`tests/test_loop_action_tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_action_tools.py), [`tests/test_loop_agentic_planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_agentic_planner.py), [`tests/test_loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_ai_bridge.py), [`tests/test_loop_apt_distil.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_apt_distil.py), [`tests/test_loop_artex_ports.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_artex_ports.py), [`tests/test_loop_auto_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_auto_orchestrator.py), [`tests/test_loop_broadcast.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_broadcast.py), [`tests/test_loop_chain_perceptor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_chain_perceptor.py), [`tests/test_loop_citation_judge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_citation_judge.py), [`tests/test_loop_cli_catalog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_cli_catalog.py), [`tests/test_loop_code_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_code_scope.py), [`tests/test_loop_codemode_repair.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_codemode_repair.py), [`tests/test_loop_cold_graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_cold_graph.py), [`tests/test_loop_cold_overview.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_cold_overview.py), [`tests/test_loop_compaction_parity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_compaction_parity.py), [`tests/test_loop_configurator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_configurator.py), [`tests/test_loop_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_context.py), [`tests/test_loop_context_telemetry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_context_telemetry.py), [`tests/test_loop_coordination.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_coordination.py), [`tests/test_loop_deadline_settle.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_deadline_settle.py), [`tests/test_loop_decision_log.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_decision_log.py), [`tests/test_loop_destructive.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_destructive.py), [`tests/test_loop_deterministic_first.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_deterministic_first.py), [`tests/test_loop_deterministic_mode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_deterministic_mode.py), [`tests/test_loop_discovery_gate.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_discovery_gate.py), [`tests/test_loop_dreamer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_dreamer.py), [`tests/test_loop_evidence_enforcement.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_evidence_enforcement.py), [`tests/test_loop_findings_flow.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_findings_flow.py), [`tests/test_loop_force_graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_force_graph.py), [`tests/test_loop_goal_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_goal_agent.py), [`tests/test_loop_goal_proof.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_goal_proof.py), [`tests/test_loop_guard_audit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_guard_audit.py), [`tests/test_loop_handoff_autopwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_handoff_autopwn.py), [`tests/test_loop_hardening_quickwins.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_hardening_quickwins.py), [`tests/test_loop_harness.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_harness.py), [`tests/test_loop_harness_prompts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_harness_prompts.py), [`tests/test_loop_idempotent_retest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_idempotent_retest.py), [`tests/test_loop_intel_projection.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_intel_projection.py), [`tests/test_loop_intent_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_intent_context.py), [`tests/test_loop_intent_delete.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_intent_delete.py), [`tests/test_loop_intercept_rules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_intercept_rules.py), [`tests/test_loop_knowledge_pack.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_knowledge_pack.py), [`tests/test_loop_lazymode_first.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_lazymode_first.py), [`tests/test_loop_lazymode_size.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_lazymode_size.py), [`tests/test_loop_lease_fencing.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_lease_fencing.py), [`tests/test_loop_leases_integration.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_leases_integration.py), [`tests/test_loop_lessons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_lessons.py), [`tests/test_loop_llm_extract.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_llm_extract.py), [`tests/test_loop_llm_metrics.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_llm_metrics.py), [`tests/test_loop_llm_profile_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_llm_profile_surface.py), [`tests/test_loop_llm_resilience.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_llm_resilience.py), [`tests/test_loop_llm_rotation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_llm_rotation.py), [`tests/test_loop_llm_router.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_llm_router.py), [`tests/test_loop_model_retry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_model_retry.py), [`tests/test_loop_network_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_network_scope.py), [`tests/test_loop_nmap_guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_nmap_guard.py), [`tests/test_loop_no_repeat.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_no_repeat.py), [`tests/test_loop_objective_wiring.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_objective_wiring.py), [`tests/test_loop_operator_questions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_operator_questions.py), [`tests/test_loop_parallel_workers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_parallel_workers.py), [`tests/test_loop_passive_signals.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_passive_signals.py), [`tests/test_loop_planner_contract.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_planner_contract.py), [`tests/test_loop_planner_dedupe.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_planner_dedupe.py), [`tests/test_loop_scope_traffic_evidence.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_scope_traffic_evidence.py), [`tests/test_loop_service.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_service.py), [`tests/test_loop_skill_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_skill_registry.py), [`tests/test_loop_skill_usage.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_skill_usage.py), [`tests/test_loop_spawn_side.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_spawn_side.py), [`tests/test_loop_store_race.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_store_race.py), [`tests/test_loop_supervision.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_supervision.py), [`tests/test_loop_surface_manifest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_surface_manifest.py), [`tests/test_loop_task_outcome.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_task_outcome.py), [`tests/test_loop_technique_deterministic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_technique_deterministic.py), [`tests/test_loop_terminal_fallback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_terminal_fallback.py), [`tests/test_loop_terminal_guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_terminal_guard.py), [`tests/test_loop_terminal_reason.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_terminal_reason.py), [`tests/test_loop_termination.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_termination.py), [`tests/test_loop_text_tool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_text_tool.py), [`tests/test_loop_tokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_tokens.py), [`tests/test_loop_tool_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_tool_registry.py), [`tests/test_loop_toolcall_trigger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_toolcall_trigger.py), [`tests/test_loop_traces.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_traces.py), [`tests/test_loop_triage_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_triage_model.py), [`tests/test_loop_trigger_hints.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_trigger_hints.py), [`tests/test_loop_triggered_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_triggered_agent.py), [`tests/test_loop_vocabulary_reexports.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_vocabulary_reexports.py), [`tests/test_loop_worker_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_worker_context.py), [`tests/test_loop_worker_terminal.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_worker_terminal.py), [`tests/test_loop_worker_tool_lane.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_worker_tool_lane.py), [`tests/test_loop_worker_traces.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_worker_traces.py), [`tests/test_loop_worker_writeback.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_worker_writeback.py), [`tests/test_loop_wrapup_families.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_wrapup_families.py), [`tests/test_mcp_auto_loop_wrapper.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_mcp_auto_loop_wrapper.py), [`tests/test_module_registry_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_module_registry_bridge.py), [`tests/test_orchestrator_api.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_orchestrator_api.py), [`tests/test_orchestrator_triggers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_orchestrator_triggers.py), [`tests/test_orchestrator_yaml.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_orchestrator_yaml.py), [`tests/test_planner_initial_access.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_planner_initial_access.py), [`tests/test_prior_overlay.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_prior_overlay.py), [`tests/test_replay_harness.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_replay_harness.py), [`tests/test_review_hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_review_hardening.py), [`tests/test_security_codeql_batch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_security_codeql_batch.py), [`tests/test_session_affinity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_session_affinity.py), [`tests/test_session_brief.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_session_brief.py), [`tests/test_sidequest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_sidequest.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_t0027_regressions.py), [`tests/test_target_os.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_target_os.py), [`tests/test_task_fsm.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_task_fsm.py), [`tests/test_trigger_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_trigger_policy.py), [`tests/test_wire_capture.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_wire_capture.py), [`tests/test_world_diff_retest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_world_diff_retest.py)

## modules/loop/action_spec.py
- Doc: Declarative catalogue for loop worker action tools.
- Layer: presentation
- Language: py
- Symbols:
  - `_schema` (function, line 15) `def _schema(properties)`
  - `ActionSpec` (class, line 20) `class ActionSpec`
  - `seeds` (function, line 151) `def seeds()`
  - `by_key` (function, line 156) `def by_key(key)`
  - `names` (function, line 165) `def names()`
  - `catalogue` (function, line 170) `def catalogue()`
  - `seed_dict` (method, line 31) `def seed_dict(self)`

## modules/loop/action_tools.py
- Doc: Safe worker action helpers for loop skills, experiments, flags and pivots.
- Layer: presentation
- Language: py
- Symbols:
  - `extract_flags` (function, line 35) `def extract_flags(text, limit)`
  - `_append_jsonl` (function, line 59) `def _append_jsonl(name, row)`
  - `_read_jsonl` (function, line 80) `def _read_jsonl(name, limit)`
  - `skill_plan` (function, line 114) `def skill_plan(phase, target, service, goal, lab, limit)`
  - `record_experiment` (function, line 197) `def record_experiment(name, hypothesis, outcome, metric, notes, status, task_id)`
  - `list_experiments` (function, line 244) `def list_experiments(task_id, limit)`
  - `capture_flag` (function, line 261) `def capture_flag(task_id, text, source, record, limit)`
  - `list_flags` (function, line 305) `def list_flags(task_id, limit)`
  - `install_plan` (function, line 322) `def install_plan(tool)`
  - `pivot_open` (function, line 355) `def pivot_open(ip, access_type, credential_id, hostname)`
  - `pivot_close` (function, line 397) `def pivot_close(ip)`
  - `pivot_status` (function, line 419) `def pivot_status()`
  - `beacon_status` (function, line 460) `def beacon_status(client_id, limit)`
  - `enqueue_beacon_command` (function, line 514) `def enqueue_beacon_command(client_id, command)`
  - `deploy_beacon` (function, line 543) `def deploy_beacon(target)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/auto_pivot.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_pivot.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/security_sanitizers.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py), [`modules/selection/skill_pack.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/skill_pack.py)

## modules/loop/admission.py
- Doc: FIFO admission control with a durable queue stamp.
- Layer: utility
- Language: py
- Symbols:
  - `AdmissionController` (class, line 16) `class AdmissionController`
  - `__post_init__` (method, line 27) `def __post_init__(self)`
  - `decide` (method, line 30) `def decide(self, task_id, active, now_ns)`
  - `next_task` (method, line 48) `def next_task(self)`
  - `pop` (method, line 54) `def pop(self, task_id)`
  - `reconcile` (method, line 65) `def reconcile(self, active_ids, queued_ids, now_ns)`
- Imported by: [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_tasks.py), [`tests/test_loop_admission.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_admission.py)

## modules/loop/beacon_itinerary.py
- Doc: Autonomous loop itinerary adapter for connected beacons.
- Layer: utility
- Language: py
- Symbols:
  - `run_beacon_itinerary` (function, line 15) `def run_beacon_itinerary(params, config)`
  - `_authorize` (function, line 78) `def _authorize(command)`
- Depends on: [`core/command_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_loop.py)
- Imported by: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py)

## modules/loop/beacon_lateral.py
- Doc: Lateral-movement planning for the autonomous beacon loop.
- Layer: utility
- Language: py
- Symbols:
  - `LateralCommand` (class, line 53) `class LateralCommand`
  - `is_ipv4` (function, line 69) `def is_ipv4(value)`
  - `is_private_peer` (function, line 77) `def is_private_peer(value)`
  - `parse_discovered_ips` (function, line 93) `def parse_discovered_ips(records)`
  - `parse_lateral_outcomes` (function, line 118) `def parse_lateral_outcomes(records)`
  - `_split_ips` (function, line 142) `def _split_ips(raw)`
  - `select_peers` (function, line 147) `def select_peers(discovered)`
  - `common_ports` (function, line 187) `def common_ports(services)`
  - `_push_port` (function, line 213) `def _push_port(ports, value)`
  - `plan_for_peer` (function, line 223) `def plan_for_peer(peer)`
  - `plan_lateral` (function, line 262) `def plan_lateral(peers)`
  - `next_lateral_commands` (function, line 307) `def next_lateral_commands(peers, outcomes, records)`
  - `mechanism_for` (function, line 368) `def mechanism_for(command)`

## modules/loop/beacon_pivot.py
- Doc: Operator-side pivot planning for the autonomous beacon loop.
- Layer: utility
- Language: py
- Symbols:
  - `client_ip` (function, line 42) `def client_ip(client_id)`
  - `parse_socks_ready` (function, line 55) `def parse_socks_ready(records)`
  - `parse_proxy_ready` (function, line 76) `def parse_proxy_ready(records)`
  - `pivot_command` (function, line 97) `def pivot_command(socks_port)`
  - `stop_command` (function, line 109) `def stop_command(socks_port)`
  - `write_proxychains` (function, line 121) `def write_proxychains(sessions_dir, proxy_host, proxy_port)`
  - `proxychains_filter` (function, line 164) `def proxychains_filter(config)`
  - `_run_shell` (function, line 177) `def _run_shell(command)`
  - `run_lateral` (function, line 199) `def run_lateral(peer)`
- Depends on: [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/chain_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_runner.py)

## modules/loop/boundary.py
- Doc: Untrusted-data boundary for every LLM-bound surface of the loop.
- Layer: utility
- Language: py
- Symbols:
  - `fence_result` (function, line 52) `def fence_result(content)`
  - `nonce` (function, line 70) `def nonce()`
  - `_fingerprint` (function, line 75) `def _fingerprint(content)`
  - `fence` (function, line 80) `def fence(label, content, value)`
  - `code_tail` (function, line 103) `def code_tail()`
  - `content_rules_tail` (function, line 108) `def content_rules_tail(body)`
  - `data_rules_tail` (function, line 115) `def data_rules_tail(body)`
  - `check_leakage` (function, line 122) `def check_leakage(prompt)`
  - `wrap_context_section` (function, line 135) `def wrap_context_section(label, content, sections)`
  - `tail_sections` (function, line 142) `def tail_sections(sections)`
- Depends on: [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`modules/lazy_taint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_taint.py)
- Imported by: [`modules/agent_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/agent_runner.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/local_llm_batch.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/local_llm_batch.py), [`modules/loop/dreamer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/dreamer.py), [`modules/loop/passive_signals.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/passive_signals.py), [`modules/loop/planner_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_agent.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`modules/loop/task_brief.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_brief.py), [`modules/loop/triage_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/triage_model.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_lazymode.py), [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_memory.py), [`tests/test_campaign_retrieval.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_campaign_retrieval.py), [`tests/test_loop_boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_boundary.py), [`tests/test_loop_citation_judge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_citation_judge.py)

## modules/loop/candidate_provider.py
- Doc: Planner candidate-provider contract.
- Layer: infrastructure
- Language: py
- Symbols:
  - `CandidateProvider` (class, line 18) `class CandidateProvider`
  - `default_providers` (function, line 46) `def default_providers()`
  - `collect` (method, line 29) `def collect(self, planner)`
- Imported by: [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`tests/test_loop_chain_perceptor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_chain_perceptor.py)

## modules/loop/capabilities.py
- Doc: Exploitation capability ledger for the planner.
- Layer: utility
- Language: py
- Symbols:
  - `_scrub` (function, line 19) `def _scrub(value, limit)`
  - `_meta` (function, line 30) `def _meta(node)`
  - `is_capability` (function, line 35) `def is_capability(node)`
  - `node_payload` (function, line 40) `def node_payload(node)`
  - `_coerce_ids` (function, line 56) `def _coerce_ids(raw_ids)`
  - `_valid_ids` (function, line 69) `def _valid_ids(graph, raw_ids)`
  - `record` (function, line 84) `def record(graph)`
  - `overview` (function, line 188) `def overview(graph)`
  - `closed_ids` (function, line 206) `def closed_ids(graph)`
  - `render_block` (function, line 211) `def render_block(graph, limit)`
  - `as_json` (function, line 233) `def as_json(rows)`
- Depends on: [`modules/loop/graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/graph.py)

## modules/loop/chain_perceptor.py
- Doc: Deterministic unlocked-chain perceptor over the exploration graph.
- Layer: utility
- Language: py
- Symbols:
  - `Chain` (class, line 40) `class Chain`
  - `_meta` (function, line 59) `def _meta(node)`
  - `_text` (function, line 64) `def _text(node)`
  - `_node_id` (function, line 68) `def _node_id(node)`
  - `_host_in` (function, line 72) `def _host_in(text, meta)`
  - `_contains` (function, line 81) `def _contains(text, markers)`
  - `_active` (function, line 92) `def _active(node)`
  - `_open_texts` (function, line 96) `def _open_texts(graph)`
  - `_already_open` (function, line 104) `def _already_open(open_texts, host, keywords)`
  - `_classify_finding` (function, line 120) `def _classify_finding(node)`
  - `perceive` (function, line 139) `def perceive(graph)`
  - `render_block` (function, line 365) `def render_block(chains, limit)`
  - `query_graph` (function, line 378) `def query_graph(graph, credentials)`
  - `as_dict` (method, line 51) `def as_dict(self)`
  - `add_surface` (function, line 164) `def add_surface(kind, host, node_id)`
  - `add` (function, line 224) `def add(rule, priority, host, preconds, action, evidence)`
  - `has_rce` (function, line 265) `def has_rce(host)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/finding_class.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_class.py)

## modules/loop/channel_secrets.py
- Doc: Channel secret sealing for loop credential stores.
- Layer: utility
- Language: py
- Symbols:
  - `_channel_encryption_key` (function, line 22) `def _channel_encryption_key()`
  - `_encrypt_channel_secret` (function, line 38) `def _encrypt_channel_secret(plaintext)`
  - `_decrypt_channel_secret` (function, line 74) `def _decrypt_channel_secret(stored)`
- Depends on: [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/stores.py)

## modules/loop/code_scope.py
- Doc: Scope gate for code-mode (lazymode) scripts.
- Layer: utility
- Language: py
- Symbols:
  - `_normalise_host` (function, line 32) `def _normalise_host(raw)`
  - `_is_valid_host` (function, line 42) `def _is_valid_host(host)`
  - `extract_hosts` (function, line 53) `def extract_hosts(script)`
  - `_is_local` (function, line 79) `def _is_local(host)`
  - `operator_hosts` (function, line 90) `def operator_hosts(values)`
  - `out_of_scope_hosts` (function, line 101) `def out_of_scope_hosts(task_id, store, script, payload)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)
- Imported by: [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_lazymode.py)

## modules/loop/codemode_lessons.py
- Doc: Persisted code-mode repair cheat sheet for the loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `_clean` (function, line 40) `def _clean(text, limit)`
  - `error_signature` (function, line 47) `def error_signature(error)`
  - `extract_fix_note` (function, line 67) `def extract_fix_note(script)`
  - `diff_summary` (function, line 76) `def diff_summary(previous, current)`
  - `_lesson_path` (function, line 94) `def _lesson_path()`
  - `_cheatsheet_path` (function, line 99) `def _cheatsheet_path()`
  - `_read_rows` (function, line 104) `def _read_rows(path)`
  - `_render_markdown` (function, line 127) `def _render_markdown(rows)`
  - `record_lesson` (function, line 152) `def record_lesson()`
  - `load_lessons` (function, line 214) `def load_lessons(limit)`
  - `render_for_prompt` (function, line 220) `def render_for_prompt(intent_text, limit)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)
- Imported by: [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_lazymode.py)

## modules/loop/cold_compactor.py
- Doc: Cold compactor contract extracted from ``modules.lazy_loop``.
- Layer: utility
- Language: py
- Symbols:
  - `_host` (function, line 20) `def _host()`
  - `ColdCompactor` (class, line 27) `class ColdCompactor`
  - `__init__` (method, line 35) `def __init__(self, graph, activity)`
  - `_cold_path` (method, line 40) `def _cold_path(self)`
  - `_load_cold` (method, line 44) `def _load_cold(self)`
  - `_save_cold` (method, line 48) `def _save_cold(self, payload)`
  - `_bodies_path` (method, line 52) `def _bodies_path(self)`
  - `_load_bodies` (method, line 56) `def _load_bodies(self)`
  - `_save_bodies` (method, line 60) `def _save_bodies(self, payload)`
  - `_request_bodies` (method, line 64) `def _request_bodies(self, blocks, cold)`
  - `_noa_archive` (method, line 113) `def _noa_archive(self, signature, members, anchors)`
  - `noa_archives` (method, line 145) `def noa_archives(self, limit)`
  - `_apply_stored_bodies` (method, line 170) `def _apply_stored_bodies(self, bodies)`
  - `_is_live_intent` (method, line 194) `def _is_live_intent(self, node)`
  - `_foldable` (method, line 198) `def _foldable(self, node)`
  - `hot_set` (method, line 204) `def hot_set(self)`
  - `structural_cold` (method, line 210) `def structural_cold(self, hot)`
  - `_content_versions` (method, line 216) `def _content_versions(self)`
  - `_block_signature` (method, line 222) `def _block_signature(self, members, anchors, versions)`
  - `_group` (method, line 228) `def _group(self, eligible)`
  - `covered_members` (method, line 234) `def covered_members(self)`
  - `on_planner_round` (method, line 246) `def on_planner_round(self)`
  - `compact` (method, line 287) `def compact(self, threshold, mode, debounce_sec)`
  - `expand` (method, line 416) `def expand(self, digest_id, role)`
  - `cold_index` (method, line 440) `def cold_index(self)`
  - `unfolded` (method, line 458) `def unfolded(self, limit)`
  - `digest_overview` (method, line 474) `def digest_overview(self)`
  - `_worker` (function, line 85) `def _worker(work)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop/cold_graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/cold_graph.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)

## modules/loop/cold_graph.py
- Doc: Cold-graph primitives: hot set, structural cold, signatures and grouping.
- Layer: utility
- Language: py
- Symbols:
  - `is_live_intent` (function, line 15) `def is_live_intent(node)`
  - `is_foldable` (function, line 20) `def is_foldable(node)`
  - `is_digest` (function, line 28) `def is_digest(node)`
  - `hot_set` (function, line 33) `def hot_set(nodes, edges, live)`
  - `structural_cold` (function, line 71) `def structural_cold(nodes, hot, foldable)`
  - `content_versions` (function, line 82) `def content_versions(nodes)`
  - `block_signature` (function, line 91) `def block_signature(members, anchors, versions)`
  - `covered_members` (function, line 101) `def covered_members(nodes)`
  - `group` (function, line 116) `def group(eligible, edges, nodes, min_members)`
  - `_find` (function, line 147) `def _find(value)`
  - `_union` (function, line 153) `def _union(left, right)`
- Imported by: [`modules/loop/cold_compactor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/cold_compactor.py)

## modules/loop/command_pipeline.py
- Doc: Shared preflight pipeline for worker side-channel and remote commands.
- Layer: utility
- Language: py
- Symbols:
  - `CommandPipeline` (class, line 24) `class CommandPipeline`
  - `__init__` (method, line 32) `def __init__(self, worker)`
  - `preflight` (method, line 35) `def preflight(self, intent, command)`
- Imported by: [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py)

## modules/loop/command_sanitize.py
- Doc: Worker command sanitizer: hallucination and target-drift guards.
- Layer: utility
- Language: py
- Symbols:
  - `plausible_command` (function, line 24) `def plausible_command(command)`
  - `looks_like_prose` (function, line 57) `def looks_like_prose(command)`
  - `_is_host_like_target` (function, line 88) `def _is_host_like_target(value)`
  - `_is_file_like_value` (function, line 100) `def _is_file_like_value(value)`
  - `_netcat_idle_timeout` (function, line 149) `def _netcat_idle_timeout(command)`
  - `_sudo_unavailable` (function, line 217) `def _sudo_unavailable(output)`
  - `_is_ip_literal` (function, line 223) `def _is_ip_literal(value)`
  - `_valid_nmap_port_spec` (function, line 237) `def _valid_nmap_port_spec(value)`
  - `strip_framework_prefix` (function, line 258) `def strip_framework_prefix(command)`
  - `_quote_token` (function, line 285) `def _quote_token(token)`
  - `_join_shell_tokens` (function, line 299) `def _join_shell_tokens(tokens)`
  - `_normalize_tool_flags` (function, line 315) `def _normalize_tool_flags(head, tokens)`
  - `repair_worker_command` (function, line 351) `def repair_worker_command(command, target)`
  - `_host_from_token` (function, line 436) `def _host_from_token(token)`
  - `strip_loop_ui_noise` (function, line 501) `def strip_loop_ui_noise(text)`
  - `action_family` (function, line 562) `def action_family(text)`
- Depends on: [`core/host_policy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py), [`modules/loop/flags_catalog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/flags_catalog.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`tests/test_hardening_round.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_hardening_round.py), [`tests/test_loop_agentic_planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_agentic_planner.py), [`tests/test_loop_no_repeat.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_no_repeat.py)

## modules/loop/command_surface.py
- Doc: Explicit LazyOwn-cmd2 versus external-shell command surfaces for the loop.
- Layer: utility
- Language: py
- Symbols:
  - `SurfaceDecision` (class, line 186) `class SurfaceDecision`
  - `normalize_surface` (function, line 214) `def normalize_surface(value)`
  - `command_head` (function, line 227) `def command_head(command)`
  - `_allowlisted_install_recipe` (function, line 246) `def _allowlisted_install_recipe(command)`
  - `_resolve_install` (function, line 257) `def _resolve_install(command, head, requested)`
  - `_known_lazyown` (function, line 282) `def _known_lazyown(command, head)`
  - `_known_lazyown_head` (function, line 307) `def _known_lazyown_head(head)`
  - `_unquoted_control_error` (function, line 327) `def _unquoted_control_error(text)`
  - `_denied_shell_head` (function, line 372) `def _denied_shell_head(head)`
  - `shell_argv` (function, line 388) `def shell_argv(command)`
  - `_resolve_lazyown` (function, line 422) `def _resolve_lazyown(command, head, requested)`
  - `_resolve_shell` (function, line 479) `def _resolve_shell(command, head, requested)`
  - `resolve_command` (function, line 500) `def resolve_command(command, surface)`
  - `resolve_tool_command` (function, line 557) `def resolve_tool_command(command, surface)`
  - `execute_shell_argv` (function, line 580) `def execute_shell_argv(command, on_output, timeout_sec)`
  - `resolve_for_step` (function, line 602) `def resolve_for_step(command, surface)`
  - `ok` (method, line 209) `def ok(self)`
- Depends on: [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_registry.py), [`modules/lazy_cli_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_cli_bridge.py), [`modules/lazy_installer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_installer.py), [`modules/loop/intercept_rules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/intercept_rules.py)
- Imported by: [`modules/loop/executor_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/executor_surface.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py), [`modules/loop/worker_execution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_execution.py), [`tests/test_loop_command_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_command_surface.py)

## modules/loop/configurator.py
- Doc: Flask configurator service for the autonomous loop.
- Layer: infrastructure
- Language: py
- Symbols:
  - `_bool` (function, line 30) `def _bool(value)`
  - `selector_names` (function, line 44) `def selector_names()`
  - `snapshot` (function, line 54) `def snapshot()`
  - `apply` (function, line 105) `def apply(body)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/local_llm_profile.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/local_llm_profile.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## modules/loop/context.py
- Doc: Explicit composition boundary for loop subsystems.
- Layer: utility
- Language: py
- Symbols:
  - `LoopPorts` (class, line 23) `class LoopPorts`
  - `LoopContext` (class, line 49) `class LoopContext`
  - `LoopRuntime` (class, line 139) `class LoopRuntime`
  - `__init__` (method, line 59) `def __init__(self, task_id, ports, host)`
  - `for_task` (method, line 71) `def for_task(cls, task_id, ports)`
  - `for_host` (method, line 76) `def for_host(cls, host, task_id)`
  - `store_path` (method, line 80) `def store_path(self, name)`
  - `load_json` (method, line 84) `def load_json(self, path, default)`
  - `save_json` (method, line 88) `def save_json(self, path, payload)`
  - `read_jsonl` (method, line 92) `def read_jsonl(self, path, limit)`
  - `append_jsonl` (method, line 96) `def append_jsonl(self, path, rows)`
  - `now` (method, line 100) `def now(self)`
  - `local_llm_gate` (method, line 104) `def local_llm_gate(self)`
  - `activity_log` (method, line 110) `def activity_log(self, task_id)`
  - `task_store` (method, line 116) `def task_store(self)`
  - `_legacy_host` (method, line 122) `def _legacy_host(self)`
  - `_legacy_attr` (method, line 129) `def _legacy_attr(self, name)`
  - `__getattr__` (method, line 132) `def __getattr__(self, name)`
  - `context` (method, line 143) `def context(task_id)`
  - `for_host` (method, line 148) `def for_host(host, task_id)`
  - `deep_get` (method, line 153) `def deep_get(mapping, dotted, default)`
  - `dump` (method, line 163) `def dump(payload)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)
- Imported by: [`modules/loop/evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/evidence_store.py), [`modules/loop/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_pool.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`modules/loop/state.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/state.py), [`modules/loop/traffic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/traffic.py), [`tests/test_loop_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_context.py), [`tests/test_loop_refactor_ratchet.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_refactor_ratchet.py)

## modules/loop/context_telemetry.py
- Doc: Size-only LLM context telemetry.
- Layer: utility
- Language: py
- Symbols:
  - `_conn` (function, line 43) `def _conn()`
  - `enabled` (function, line 53) `def enabled()`
  - `byte_size` (function, line 63) `def byte_size(value)`
  - `_content_text` (function, line 71) `def _content_text(content)`
  - `measure_messages` (function, line 80) `def measure_messages(messages)`
  - `measure_tools` (function, line 114) `def measure_tools(tools)`
  - `record` (function, line 127) `def record(task_id, lane, model)`
  - `summary` (function, line 207) `def summary(days, task_id, top)`
  - `reset` (function, line 247) `def reset(task_id)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop/state_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/state_db.py)

## modules/loop/control_plane.py
- Doc: Operator control-plane precheck for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `precheck_control` (function, line 23) `def precheck_control(control, target, objective_id, step_n, emit, loop, wait_until_unpaused, poll_interval, max_wait)`
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py), [`tests/test_control_plane.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_control_plane.py)

## modules/loop/coverage_frontier.py
- Doc: Coverage frontier: the highest-value untested surface for the planner.
- Layer: utility
- Language: py
- Symbols:
  - `enabled` (function, line 23) `def enabled(task_id, store)`
  - `_scope` (function, line 31) `def _scope(store, task_id)`
  - `rows` (function, line 39) `def rows(task_id, graph, assets, store, top_n)`
  - `open_count` (function, line 95) `def open_count(task_id, graph, assets, store)`
  - `render` (function, line 103) `def render(task_id, graph, assets, store, top_n, wrapup)`
  - `as_json` (function, line 132) `def as_json(rows_list, total)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## modules/loop/coverage_ledger.py
- Doc: Per-task coverage ledger ported from the LazyOwn planning contract.
- Layer: utility
- Language: py
- Symbols:
  - `_ledger_path` (function, line 27) `def _ledger_path(task_id)`
  - `record` (function, line 32) `def record(task_id, surface, risk_area, outcome, evidence, reason, worker, intent_id)`
  - `entries` (function, line 92) `def entries(task_id, limit)`
  - `gaps` (function, line 114) `def gaps(rows)`
  - `render` (function, line 127) `def render(task_id, wrapup, max_gaps)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)

## modules/loop/daemon_reward.py
- Doc: Single-responsibility contract for the autonomous daemon's RL step reward.
- Layer: utility
- Language: py
- Symbols:
  - `_Trainer` (class, line 85) `class _Trainer(Protocol)`
  - `RLStepResult` (class, line 104) `class RLStepResult`
  - `_shell_evidence` (function, line 116) `def _shell_evidence(output)`
  - `compute_step_reward` (function, line 126) `def compute_step_reward(output, command, phase, success, findings, prev_cmds)`
  - `record_rl_feedback` (function, line 189) `def record_rl_feedback(trainer, source, command, phase, output, success, findings, prev_cmds, prior_ema, detection_prob)`
  - `encode_state` (method, line 88) `def encode_state(self, task_type, engagement_phase, recent_reward_ema)`
  - `update` (method, line 90) `def update(self, state, action, reward, next_state, candidates, detection_prob)`
  - `save` (method, line 100) `def save(self)`
- Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit_bridge.py)
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py), [`tests/test_daemon_reward_contract.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_daemon_reward_contract.py)

## modules/loop/deadline.py
- Doc: Task deadline, settle drain, and terminal first-writer-wins.
- Layer: utility
- Language: py
- Symbols:
  - `TaskClock` (class, line 19) `class TaskClock`
  - `first_terminal` (function, line 62) `def first_terminal(current, proposed)`
  - `is_terminal` (function, line 78) `def is_terminal(status)`
  - `settle_plan` (function, line 83) `def settle_plan(inflight, grace_sec)`
  - `final_directive` (function, line 100) `def final_directive()`
  - `expired` (method, line 32) `def expired(self, now)`
  - `settle_deadline` (method, line 45) `def settle_deadline(self)`
  - `in_grace` (method, line 49) `def in_grace(self, now)`
  - `remaining` (method, line 54) `def remaining(self, now)`
- Imported by: [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py)

## modules/loop/decision_log.py
- Doc: Reproducible decision ledger for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `digest` (function, line 51) `def digest(text)`
  - `_canonical` (function, line 68) `def _canonical(value)`
  - `context_digest` (function, line 90) `def context_digest(ctx)`
  - `config_digest` (function, line 115) `def config_digest(config)`
  - `new_run_id` (function, line 137) `def new_run_id()`
  - `DecisionRecord` (class, line 143) `class DecisionRecord`
  - `_rotate` (function, line 182) `def _rotate(path)`
  - `record` (function, line 192) `def record(rec, path)`
  - `read_records` (function, line 221) `def read_records(path)`
  - `filtered_rows` (function, line 248) `def filtered_rows(items)`

## modules/loop/destructive.py
- Doc: Destructive-command classification and the confirm-destructive gate.
- Layer: utility
- Language: py
- Symbols:
  - `destructive_pattern_matches` (function, line 55) `def destructive_pattern_matches(command)`
  - `is_destructive_command` (function, line 70) `def is_destructive_command(command)`
  - `task_confirm_override` (function, line 75) `def task_confirm_override(task_id, store)`
  - `confirmation_required` (function, line 101) `def confirmation_required(command, task_id, store)`
  - `bypass_confirmation` (function, line 125) `def bypass_confirmation(command, task_id, store)`
  - `catalogue` (function, line 139) `def catalogue()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/stores.py)
- Imported by: [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py)


Next: [KB_loop_p2.md](Agent-KB_loop_p2)
