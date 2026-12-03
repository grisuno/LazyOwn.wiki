# Subsystem: loop (page 2 of 2)
Previous: [KB_loop.md](Agent-KB_loop)

## modules/loop/triage_scheduler.py
- Doc: Difficulty-triage scheduling for the autonomous multi-target loop.
- Layer: infrastructure
- Language: py
- Symbols:
  - `_clamp01` (function, line 31) `def _clamp01(value)`
  - `estimate_difficulty` (function, line 36) `def estimate_difficulty(facts)`
  - `_item` (function, line 73) `def _item(record)`
  - `TriageScheduler` (class, line 85) `class TriageScheduler`
  - `__init__` (method, line 92) `def __init__(self, stop_loss_attempts, salvage_progress, hard_threshold)`
  - `should_stop` (method, line 110) `def should_stop(self, record)`
  - `route` (method, line 122) `def route(self, record)`
  - `order` (method, line 133) `def order(self, records)`
  - `pick_next` (method, line 172) `def pick_next(self, records)`
  - `normal_key` (function, line 156) `def normal_key(record)`
  - `salvage_key` (function, line 163) `def salvage_key(record)`
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py), [`tests/test_triage_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_triage_scheduler.py)

## modules/loop/worker_agentic.py
- Doc: WorkerAgenticMixin: Tool-calling agent loop and LLM step planning for a loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `_is_destructive_or_malformed` (function, line 43) `def _is_destructive_or_malformed(command)`
  - `_capable_member_chain` (function, line 60) `def _capable_member_chain(members)`
  - `_planner_temperature` (function, line 87) `def _planner_temperature()`
  - `_verb_of` (function, line 102) `def _verb_of(command)`
  - `_loop_deterministic` (function, line 112) `def _loop_deterministic()`
  - `_is_placeholder_steps` (function, line 129) `def _is_placeholder_steps(steps)`
  - `_strip_command` (function, line 143) `def _strip_command(raw)`
  - `_extract_llm_commands` (function, line 148) `def _extract_llm_commands(reply)`
  - `_try_json_commands` (function, line 189) `def _try_json_commands(text)`
  - `WorkerAgenticMixin` (class, line 225) `class WorkerAgenticMixin`
  - `_push` (function, line 170) `def _push(value)`
  - `_agent_checkpoint` (method, line 235) `def _agent_checkpoint(self, intent)`
  - `_drain_steer` (method, line 252) `def _drain_steer(self, intent)`
  - `_agent_preflight` (method, line 263) `def _agent_preflight(self, intent, command)`
  - `_agent_tools` (method, line 296) `def _agent_tools(self, intent, executor, transcripts, budget, intercept, retry_state)`
  - `_agent_verb_catalog` (method, line 497) `def _agent_verb_catalog(self)`
  - `_agent_os_hint` (method, line 525) `def _agent_os_hint(self, intent)`
  - `_agent_system_prompt` (method, line 541) `def _agent_system_prompt(self, intent)`
  - `_agentic_try` (method, line 596) `def _agentic_try(self, intent, outcome, transcripts, executor, budget, intercept, retry_state, deadline)`
  - `_with_llm_steps` (method, line 742) `def _with_llm_steps(self, intent, steps, prior_text)`
  - `_llm_steps` (method, line 796) `def _llm_steps(self, intent, prior_text)`
  - `_blocked_verbs` (method, line 953) `def _blocked_verbs(self)`
  - `_guard_rules` (method, line 971) `def _guard_rules(self)`
  - `_record_llm_decision` (method, line 993) `def _record_llm_decision(self, intent, prompt, reply, candidates, chosen, filtered)`
  - `_decision_context` (method, line 1045) `def _decision_context(self, intent)`
  - `_guard_filter` (method, line 1091) `def _guard_filter(self, intent, candidates)`
  - `_record_deterministic_decision` (method, line 1122) `def _record_deterministic_decision(self, intent, candidates, chosen, filtered)`
  - `run_command` (function, line 308) `def run_command(command, background)`
  - `record_fact` (function, line 335) `def record_fact(text)`
  - `report_finding` (function, line 344) `def report_finding(name, evidence, severity)`
  - `traffic_search` (function, line 355) `def traffic_search(query)`
  - `graph_state` (function, line 368) `def graph_state()`
  - `shell_open` (function, line 400) `def shell_open()`
  - `shell_send` (function, line 404) `def shell_send(command)`
  - `job_status` (function, line 408) `def job_status(job_id)`
  - `job_output` (function, line 416) `def job_output(job_id)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_registry.py), [`modules/guard_rules.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/guard_rules.py), [`modules/harness.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/harness.py), [`modules/lazy_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_agent.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/lazy_skills.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_skills.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py), [`modules/loop/command_sanitize.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/command_sanitize.py), [`modules/outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/outcome_attribution.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py), [`tests/test_lazy_worker_safety.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazy_worker_safety.py), [`tests/test_loop_decision_log.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_decision_log.py), [`tests/test_loop_deterministic_mode.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_deterministic_mode.py), [`tests/test_loop_verb_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_loop_verb_capabilities.py), [`tests/test_outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_outcome_attribution.py)

## modules/loop/worker_execution.py
- Doc: WorkerExecutionMixin: Command execution, background jobs and persistent-shell lifecycle for a...
- Layer: utility
- Language: py
- Symbols:
  - `WorkerExecutionMixin` (class, line 10) `class WorkerExecutionMixin`
  - `_start_background_job` (method, line 22) `def _start_background_job(self, command, intent, transcripts)`
  - `_open_shell_session` (method, line 55) `def _open_shell_session(self, intent)`
  - `_send_shell` (method, line 90) `def _send_shell(self, command, intent, timeout_sec)`
  - `_close_shell_session` (method, line 126) `def _close_shell_session(self)`
  - `_denied` (method, line 153) `def _denied(self, command)`
  - `_auto_approve` (method, line 164) `def _auto_approve(self, command)`
  - `_missing_tool` (method, line 176) `def _missing_tool(self, command)`
  - `_run` (method, line 192) `def _run(self, command, executor)`
  - `_resolved_command` (method, line 239) `def _resolved_command(self, command)`
  - `_work` (function, line 35) `def _work()`
  - `_reader` (function, line 77) `def _reader()`
- Depends on: [`modules/auto_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_registry.py), [`modules/custom_tools.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/custom_tools.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

## modules/loop/worker_gating.py
- Doc: WorkerGatingMixin: Scope, operating-system and privilege gates for a loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `WorkerGatingMixin` (class, line 6) `class WorkerGatingMixin`
  - `_scope_allows_target` (method, line 17) `def _scope_allows_target(self, target)`
  - `_lab_scope_default` (method, line 27) `def _lab_scope_default(self, target)`
  - `_os_gate` (method, line 53) `def _os_gate(self, intent, command)`
  - `_learn_os` (method, line 79) `def _learn_os(self, intent, command, output)`
  - `_sudo_guard` (method, line 103) `def _sudo_guard(self, intent, command)`
  - `_downgrade_privileged` (method, line 130) `def _downgrade_privileged(self, command, target)`
  - `_command_in_scope` (method, line 160) `def _command_in_scope(self, command)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/verb_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/verb_capabilities.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py)

## modules/loop/worker_lazymode.py
- Doc: Code-mode (lazymode) first attempt for the loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `_member_sizes_b` (function, line 48) `def _member_sizes_b(members)`
  - `WorkerLazymodeMixin` (class, line 75) `class WorkerLazymodeMixin`
  - `_lazymode_enabled` (method, line 83) `def _lazymode_enabled(self)`
  - `_lazymode_payload` (method, line 97) `def _lazymode_payload()`
  - `_codemode_max_tokens` (method, line 106) `def _codemode_max_tokens(self)`
  - `_codemode_timeout` (method, line 114) `def _codemode_timeout(self)`
  - `_model_too_small` (method, line 122) `def _model_too_small(self, members)`
  - `_sdk_surface` (method, line 150) `def _sdk_surface()`
  - `_recent_facts` (method, line 175) `def _recent_facts(self)`
  - `_codemode_prompt` (method, line 189) `def _codemode_prompt(self, intent, target)`
  - `_extract_script` (method, line 228) `def _extract_script(reply)`
  - `_result_text` (method, line 248) `def _result_text(result)`
  - `_lazymode_try` (method, line 262) `def _lazymode_try(self, intent, outcome, transcripts, executor, budget, deadline)`
  - `_codemode_has_content` (method, line 420) `def _codemode_has_content(result)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/sdk/lazymode/__init__.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_t0027_regressions.py)

## modules/loop/worker_memory.py
- Doc: WorkerMemoryMixin: Durable and in-session memory behaviour for a loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `WorkerMemoryMixin` (class, line 11) `class WorkerMemoryMixin`
  - `_failure_memory` (method, line 23) `def _failure_memory(self)`
  - `_fact_memory_store` (method, line 43) `def _fact_memory_store(self)`
  - `_remember_fact` (method, line 51) `def _remember_fact(self, intent, command, output)`
  - `_recall_facts` (method, line 60) `def _recall_facts(self, query, k)`
  - `_absorb_reaction` (method, line 67) `def _absorb_reaction(self, intent, command, output)`
  - `_attribute_outcome` (method, line 127) `def _attribute_outcome(self, intent, command, output)`
- Depends on: [`modules/auto_loop_memory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/auto_loop_memory.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop_guardrails.py), [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/mediation/contracts.py), [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/mediation/hub.py), [`modules/outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/outcome_attribution.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/loop/__init__.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_t0027_regressions.py)

