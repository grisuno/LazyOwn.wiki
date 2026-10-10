# API (page 17 of 20)
Previous: [API_p16.md](Agent-API_p16)

## skills/sessions_watcher.py
Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/core/logging.py), [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/event_engine.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/logging_config.py), [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/lazyown_facts.py), [`skills/lazyown_objective.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/lazyown_objective.py)
Imported by: [`skills/lazyown_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/lazyown_daemon.py)
- `_Handler.on_created` (method) [`skills/sessions_watcher.py:376`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/sessions_watcher.py#L376) `def on_created(self, event)`
- `_Handler.on_modified` (method) [`skills/sessions_watcher.py:380`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/sessions_watcher.py#L380) `def on_modified(self, event)`
- `main` (function) [`skills/sessions_watcher.py:430`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/sessions_watcher.py#L430) `def main()`

## skills/setup.sh
- `info` (function) [`skills/setup.sh:15`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/setup.sh#L15)
- `warn` (function) [`skills/setup.sh:16`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/setup.sh#L16)
- `die` (function) [`skills/setup.sh:17`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/setup.sh#L17)
- `paths_for_sudo` (function) [`skills/setup.sh:61`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/setup.sh#L61) -- Collect paths that exist on this system
- `add_nopasswd` (function) [`skills/setup.sh:92`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/setup.sh#L92)

## skills/swan_agent.py
Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/core/logging.py), [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/detection_oracle.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/logging_config.py), [`modules/moe_router.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/moe_router.py), [`modules/rl_trainer.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/rl_trainer.py), [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/hive_mind.py), [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/lazyown_groq_agents.py), [`skills/lazyown_policy.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/lazyown_policy.py)
Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/autonomous_daemon.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/lazyown_mcp.py), [`skills/unified_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py), [`tests/test_moe_rl_swan.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/tests/test_moe_rl_swan.py)
- `SwanResult.is_success` (method) [`skills/swan_agent.py:167`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L167) `def is_success(self)`
- `IResultAggregator.aggregate` (method) [`skills/swan_agent.py:209`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L209) `def aggregate(self, task_type, goal, votes)` -- Return (synthesis_text, consensus_confidence).
- `ISwanOrchestrator.run` (method) [`skills/swan_agent.py:226`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L226) `def run(self, task_type, goal, engagement_phase, timeout)` -- Execute with the best single expert and return result.
- `ISwanOrchestrator.ensemble_run` (method) [`skills/swan_agent.py:236`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L236) `def ensemble_run(self, task_type, goal, n_experts, engagement_phase, timeout)` -- Execute with top-N experts in parallel and synthesize results.
- `WeightedTextAggregator.aggregate` (method) [`skills/swan_agent.py:264`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L264) `def aggregate(self, task_type, goal, votes)`
- `ExpertExecutor.execute` (method) [`skills/swan_agent.py:351`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L351) `def execute(self, expert_id, backend, model, goal, task_type, timeout, api_key)` -- Run the expert and return a SwanResult.
- `OutcomeEvaluator.evaluate` (method) [`skills/swan_agent.py:479`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L479) `def evaluate(self, result, task_type)` -- Return (reward, detection_prob).
- `SwanOrchestrator.__init__` (method) [`skills/swan_agent.py:572`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L572) `def __init__(self, executor, evaluator, aggregator, api_key)`
- `SwanOrchestrator.run` (method) [`skills/swan_agent.py:592`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L592) `def run(self, task_type, goal, engagement_phase, timeout)` -- Execute the task with the best single expert selected by the MoE+RL router.
- `SwanOrchestrator.ensemble_run` (method) [`skills/swan_agent.py:680`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L680) `def ensemble_run(self, task_type, goal, n_experts, engagement_phase, timeout)` -- Execute with top-N experts in parallel and synthesize results.
- `SwanOrchestrator.status` (method) [`skills/swan_agent.py:763`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L763) `def status(self)` -- Return a diagnostic snapshot of the SWAN system.
- `SwanOrchestrator.mcp_swan_run` (method) [`skills/swan_agent.py:945`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L945) `def mcp_swan_run(task_type, goal, phase)` -- Route and execute a task with the best MoE+RL-selected expert.
- `SwanOrchestrator.mcp_swan_ensemble` (method) [`skills/swan_agent.py:968`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L968) `def mcp_swan_ensemble(task_type, goal, n_experts, phase)` -- Run top-N experts in parallel and return a synthesized result.
- `SwanOrchestrator.mcp_swan_status` (method) [`skills/swan_agent.py:996`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L996) `def mcp_swan_status()` -- Return SWAN system status: expert weights, RL epsilon, performance.
- `SwanOrchestrator.mcp_swan_route` (method) [`skills/swan_agent.py:1003`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L1003) `def mcp_swan_route(task_type, goal)` -- Show which expert would be selected for a task without executing.
- `SwanOrchestrator.get_swan` (method) [`skills/swan_agent.py:1039`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py#L1039) `def get_swan(api_key)` -- Return (or create) the module-level singleton SwanOrchestrator.

## skills/toposwarm_autonomous.py
Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/core/logging.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/logging_config.py), [`modules/reactive_engine.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/reactive_engine.py), [`modules/toposwarm_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/toposwarm_bridge.py)
- `PentestState.add_finding` (method) [`skills/toposwarm_autonomous.py:145`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/toposwarm_autonomous.py#L145) `def add_finding(self, phase_name, text)`
- `PentestState.summary` (method) [`skills/toposwarm_autonomous.py:149`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/toposwarm_autonomous.py#L149) `def summary(self)`
- `PentestState.to_dict` (method) [`skills/toposwarm_autonomous.py:160`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/toposwarm_autonomous.py#L160) `def to_dict(self)`
- `AutonomousAgent.__init__` (method) [`skills/toposwarm_autonomous.py:310`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/toposwarm_autonomous.py#L310) `def __init__(self, state, no_model, verbose, effort, max_phases, json_out)`
- `AutonomousAgent.run` (method) [`skills/toposwarm_autonomous.py:432`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/toposwarm_autonomous.py#L432) `def run(self, start_phase)`
- `AutonomousAgent.main` (method) [`skills/toposwarm_autonomous.py:489`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/toposwarm_autonomous.py#L489) `def main(argv)`

## skills/unified_orchestrator.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/autonomous_daemon.py), [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/hive_mind.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/swan_agent.py)
Imported by: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/lazyown.py), [`tests/test_improvements_spec.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/tests/test_improvements_spec.py)
- `OrchestratorConfig.from_payload` (method) [`skills/unified_orchestrator.py:111`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L111) `def from_payload(cls, payload)` -- Return a config with `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/payload.json)` overrides applied.
- `OrchestratorGoal.with_defaults` (method) [`skills/unified_orchestrator.py:156`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L156) `def with_defaults(self, config)` -- Return a copy with empty fields populated from ``config``.
- `OrchestratorResult.to_dict` (method) [`skills/unified_orchestrator.py:197`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L197) `def to_dict(self)` -- Return a JSON-serialisable dictionary of the result.
- `IOrchestratorBackend.available` (method) [`skills/unified_orchestrator.py:215`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L215) `def available(self)` -- Return ``True`` when this backend can satisfy a request.
- `IOrchestratorBackend.run` (method) [`skills/unified_orchestrator.py:219`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L219) `def run(self, goal)` -- Execute ``goal`` and return a normalised :class:`OrchestratorResult`.
- `EventBus.__init__` (method) [`skills/unified_orchestrator.py:233`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L233) `def __init__(self, config, root)` -- Bind the bus to the active config.
- `EventBus.path` (method) [`skills/unified_orchestrator.py:252`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L252) `def path(self)` -- Return the resolved event file path.
- `EventBus.emit` (method) [`skills/unified_orchestrator.py:256`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L256) `def emit(self, event)` -- Append a single sanitised event to the bus.
- `BackendRegistry.__init__` (method) [`skills/unified_orchestrator.py:303`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L303) `def __init__(self, backends)` -- Bind the registry to a fixed-order tuple of backends.
- `BackendRegistry.names` (method) [`skills/unified_orchestrator.py:327`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L327) `def names(self)` -- Return the registered backend names in declaration order.
- `BackendRegistry.get` (method) [`skills/unified_orchestrator.py:331`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L331) `def get(self, name)` -- Return the backend registered as ``name`` or ``None``.
- `BackendRegistry.available` (method) [`skills/unified_orchestrator.py:335`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L335) `def available(self)` -- Return every backend that currently reports availability.
- `RouterPolicy.__init__` (method) [`skills/unified_orchestrator.py:347`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L347) `def __init__(self, config, registry)` -- Bind the policy to config and backend registry.
- `RouterPolicy.choose` (method) [`skills/unified_orchestrator.py:352`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L352) `def choose(self, goal)` -- Return the backend that should execute ``goal``.
- `DaemonBackend.__init__` (method) [`skills/unified_orchestrator.py:413`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L413) `def __init__(self, config, factory, payload)` -- Bind to config, optional engine factory and payload mapping.
- `DaemonBackend.available` (method) [`skills/unified_orchestrator.py:435`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L435) `def available(self)` -- Return ``True`` when the underlying engine can be imported.
- `DaemonBackend.run` (method) [`skills/unified_orchestrator.py:445`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L445) `def run(self, goal)` -- Execute a single-target kill-chain engagement.
- `DaemonBackend.effective_target` (method) [`skills/unified_orchestrator.py:489`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L489) `def effective_target(self, goal)` -- Return the daemon target this backend would use for ``goal``.
- `HiveBackend.__init__` (method) [`skills/unified_orchestrator.py:548`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L548) `def __init__(self, config, factory)` -- Bind to config and an optional queen factory.
- `HiveBackend.available` (method) [`skills/unified_orchestrator.py:557`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L557) `def available(self)` -- Return ``True`` when the hive engine is importable.
- `HiveBackend.run` (method) [`skills/unified_orchestrator.py:567`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L567) `def run(self, goal)` -- Plan, dispatch, collect and synthesise via the hive.
- `SwanBackend.__init__` (method) [`skills/unified_orchestrator.py:649`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L649) `def __init__(self, config, factory)` -- Bind to config and an optional orchestrator factory.
- `SwanBackend.available` (method) [`skills/unified_orchestrator.py:658`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L658) `def available(self)` -- Return ``True`` when the SWAN engine is importable.
- `SwanBackend.run` (method) [`skills/unified_orchestrator.py:668`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L668) `def run(self, goal)` -- Execute a single SWAN task and normalise the result.
- `GoalValidator.__init__` (method) [`skills/unified_orchestrator.py:752`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L752) `def __init__(self, config)` -- Bind the validator to the active configuration.
- `GoalValidator.validate` (method) [`skills/unified_orchestrator.py:756`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L756) `def validate(self, goal, mode, phase, task_type, target, drones, timeout, api_key, metadata)` -- Return a normalised goal or raise :class:`ValueError`.
- `UnifiedOrchestrator.__init__` (method) [`skills/unified_orchestrator.py:812`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L812) `def __init__(self, config, registry, router, validator, bus)` -- Bind the orchestrator to its collaborators.
- `UnifiedOrchestrator.backends` (method) [`skills/unified_orchestrator.py:828`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L828) `def backends(self)` -- Return the registered backend names in declaration order.
- `UnifiedOrchestrator.execute` (method) [`skills/unified_orchestrator.py:832`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L832) `def execute(self, goal, mode, phase, task_type, target, drones, timeout, api_key, metadata)` -- Validate, route, execute and emit one goal end-to-end.
- `UnifiedOrchestrator.build_default_orchestrator` (method) [`skills/unified_orchestrator.py:933`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/unified_orchestrator.py#L933) `def build_default_orchestrator(payload, sessions_dir)` -- Wire the canonical three-backend orchestrator.

## skills/update_knowledge.py
Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/core/logging.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/logging_config.py), [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/lazyown_parquet_db.py)
- `main` (function) [`skills/update_knowledge.py:40`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/skills/update_knowledge.py#L40) `def main(argv)`

## slack_c2_bot.py
Depends on: [`core/parsers.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/core/parsers.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/lazyown.py), [`modules/llm_adapter.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/llm_adapter.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/utils.py)
- `SecureSessionManager.__init__` (method) [`slack_c2_bot.py:29`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L29) `def __init__(self)`
- `SecureSessionManager.register_failed_attempt` (method) [`slack_c2_bot.py:34`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L34) `def register_failed_attempt(self, user_id)`
- `SecureSessionManager.check_lockout` (method) [`slack_c2_bot.py:42`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L42) `def check_lockout(self, user_id)`
- `SecureSessionManager.check_rate_limit` (method) [`slack_c2_bot.py:52`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L52) `def check_rate_limit(self, user_id)`
- `SecureSessionManager.create_session` (method) [`slack_c2_bot.py:63`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L63) `def create_session(self, user_id)`
- `SecureSessionManager.validate_session` (method) [`slack_c2_bot.py:71`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L71) `def validate_session(self, user_id)`
- `SecureSessionManager.set_client` (method) [`slack_c2_bot.py:81`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L81) `def set_client(self, user_id, client_id)`
- `SecureSessionManager.get_client` (method) [`slack_c2_bot.py:85`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L85) `def get_client(self, user_id)`
- `SecureSessionManager.capture_shell_output` (method) [`slack_c2_bot.py:95`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L95) `def capture_shell_output(cmd)`
- `SecureSessionManager.handle_message` (method) [`slack_c2_bot.py:113`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L113) `def handle_message(event, say, logger)`
- `SecureSessionManager.cmd_addcli` (method) [`slack_c2_bot.py:177`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L177) `def cmd_addcli(ack, respond, command)`
- `SecureSessionManager.cmd_clients` (method) [`slack_c2_bot.py:195`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L195) `def cmd_clients(ack, respond, command)`
- `SecureSessionManager.cmd_download` (method) [`slack_c2_bot.py:209`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L209) `def cmd_download(ack, respond, command)`
- `SecureSessionManager.handle_file` (method) [`slack_c2_bot.py:240`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L240) `def handle_file(event, say, logger)`
- `SecureSessionManager.mentioned` (method) [`slack_c2_bot.py:252`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/slack_c2_bot.py#L252) `def mentioned(ack, say, event)`

## static/js/bootstrap-4.5.2.min.js
Depends on: [`cli/show.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/cli/show.py)
- `r` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-4.5.2.min.js#L6) -- !
- `i` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-4.5.2.min.js#L6) -- !
- `n` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-4.5.2.min.js#L6) -- !
- `s` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-4.5.2.min.js#L6) -- !
- `d` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-4.5.2.min.js#L6) -- !
- `h` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-4.5.2.min.js#L6) -- !
- `i` (function) [`static/js/bootstrap-4.5.2.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-4.5.2.min.js#L6) -- !

## static/js/bootstrap-5.3.0.bundle.min.js
Depends on: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/cli/assign.py), [`cli/show.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/cli/show.py)
- `n` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `i` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `o` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `a` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `r` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `n` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `i` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `n` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `h` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !
- `M` (function) [`static/js/bootstrap-5.3.0.bundle.min.js:6`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/bootstrap-5.3.0.bundle.min.js#L6) -- !

## static/js/chart.min.js
Depends on: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/cli/assign.py), [`cli/show.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/cli/show.py), [`lazyown-docker/init.sh`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/lazyown-docker/init.sh)
- `i` (function) [`static/js/chart.min.js:7`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L7) -- !
- `h` (function) [`static/js/chart.min.js:7`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L7) -- !
- `r` (function) [`static/js/chart.min.js:7`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L7) -- !
- `it` (function) [`static/js/chart.min.js:7`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L7) -- !
- `yt` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `e` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `s` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `ye` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `o` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `m` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `s` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `Ue` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `Ge` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `i` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `y` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `a` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `Xs` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `e` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `a` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `bn` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `a` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `l` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `o` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `e` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `t` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `p` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `e` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `s` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `a` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `e` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `s` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `s` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `Se` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `s` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `r` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `i` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `e` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `d` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `s` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `e` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `n` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `o` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `s` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `n` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `o` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `y` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `g` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)
- `p` (function) [`static/js/chart.min.js:13`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/static/js/chart.min.js#L13)


Next: [API_p18.md](Agent-API_p18)
