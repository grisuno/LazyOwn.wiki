# Subsystem: loop (page 6 of 6)
Previous: [KB_loop_p5.md](Agent-KB_loop_p5)

## modules/loop/worker_lazymode.py
- Doc: Code-mode (lazymode) first attempt for the loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `_llamacpp_loaded_size_b` (function, line 56) `def _llamacpp_loaded_size_b()`
  - `_member_size_b` (function, line 111) `def _member_size_b(member)`
  - `_member_sizes_b` (function, line 136) `def _member_sizes_b(members)`
  - `WorkerLazymodeMixin` (class, line 157) `class WorkerLazymodeMixin`
  - `_codemode_repair_attempts` (method, line 165) `def _codemode_repair_attempts(self)`
  - `_codemode_cheatsheet_block` (method, line 183) `def _codemode_cheatsheet_block(self, intent, target)`
  - `_lazymode_enabled` (method, line 202) `def _lazymode_enabled(self)`
  - `_lazymode_payload` (method, line 218) `def _lazymode_payload()`
  - `_codemode_max_tokens` (method, line 227) `def _codemode_max_tokens(self)`
  - `_codemode_timeout` (method, line 235) `def _codemode_timeout(self)`
  - `_model_too_small` (method, line 243) `def _model_too_small(self, members)`
  - `_codegen_capable_members` (method, line 273) `def _codegen_capable_members(self, members, threshold)`
  - `_codegen_members` (method, line 306) `def _codegen_members(self, members)`
  - `_sdk_surface` (method, line 335) `def _sdk_surface()`
  - `_recent_facts` (method, line 360) `def _recent_facts(self)`
  - `_codemode_prompt` (method, line 374) `def _codemode_prompt(self, intent, target)`
  - `_codemode_repair_prompt` (method, line 414) `def _codemode_repair_prompt(self, base_prompt, script, error, attempt, max_repairs)`
  - `_extract_script` (method, line 457) `def _extract_script(reply)`
  - `_result_text` (method, line 477) `def _result_text(result)`
  - `_lazymode_try` (method, line 491) `def _lazymode_try(self, intent, outcome, transcripts, executor, budget, deadline)`
  - `_record_codemode_lesson` (method, line 713) `def _record_codemode_lesson(self, intent, errors, notes, failed_scripts, final_script, resolved)`
  - `_codemode_scope_denied` (method, line 753) `def _codemode_scope_denied(self, script)`
  - `_codemode_has_content` (method, line 776) `def _codemode_has_content(result)`
  - `_key` (function, line 323) `def _key(pair)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/boundary.py), [`modules/loop/code_scope.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/code_scope.py), [`modules/loop/codemode_lessons.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/codemode_lessons.py), [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/lazymode/__init__.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_t0027_regressions.py)

## modules/loop/worker_memory.py
- Doc: WorkerMemoryMixin: Durable and in-session memory behaviour for a loop worker.
- Layer: utility
- Language: py
- Symbols:
  - `WorkerMemoryMixin` (class, line 14) `class WorkerMemoryMixin`
  - `_failure_memory` (method, line 26) `def _failure_memory(self)`
  - `_fact_memory_store` (method, line 46) `def _fact_memory_store(self)`
  - `_campaign_memory` (method, line 54) `def _campaign_memory(self)`
  - `_remember_fact` (method, line 63) `def _remember_fact(self, intent, command, output)`
  - `_recall_facts` (method, line 72) `def _recall_facts(self, query, k)`
  - `_absorb_reaction` (method, line 118) `def _absorb_reaction(self, intent, command, output)`
  - `_attribute_outcome` (method, line 178) `def _attribute_outcome(self, intent, command, output)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/auto_loop_memory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/auto_loop_memory.py), [`modules/campaign_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_store.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/boundary.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_guardrails.py), [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mediation/contracts.py), [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/mediation/hub.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_attribution.py), [`modules/session_cortex.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/session_cortex.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py), [`tests/test_campaign_retrieval.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_campaign_retrieval.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_t0027_regressions.py)

## modules/loop/wrapup.py
- Doc: Settlement (wrap-up) policy for every loop lane.
- Layer: utility
- Language: py
- Symbols:
  - `Settlement` (class, line 40) `class Settlement`
  - `normalize_family` (function, line 54) `def normalize_family(family)`
  - `settlement` (function, line 69) `def settlement(agent, family)`
  - `settlement_turns` (function, line 91) `def settlement_turns(agent)`
- Depends on: [`modules/loop/harness_prompts.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/harness_prompts.py)

