# Subsystem: loop (page 2 of 2)
Previous: [KB_loop.md](Agent-KB_loop)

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
- Depends on: [`modules/auto_loop_memory.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/auto_loop_memory.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py), [`modules/loop_guardrails.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop_guardrails.py), [`modules/mediation/contracts.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/mediation/contracts.py), [`modules/mediation/hub.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/mediation/hub.py), [`modules/outcome_attribution.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/outcome_attribution.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/world_model.py)
- Imported by: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/loop/__init__.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_t0027_regressions.py)

