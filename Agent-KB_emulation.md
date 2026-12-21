# Subsystem: emulation

## modules/emulation/__init__.py
- Doc: Adversarial-emulation subsystem: one contract per module.  - ``frontier``: per-target intent...
- Layer: utility
- Language: py
- Depends on: [`modules/emulation/executor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/emulation/executor.py), [`modules/emulation/facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/emulation/facade.py), [`modules/emulation/frontier.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/emulation/frontier.py)
- Imported by: [`tests/test_emulation_facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_emulation_facade.py)

## modules/emulation/executor.py
- Doc: Thin execution adapter over :mod:`modules.emulation_runner`.
- Layer: utility
- Language: py
- Symbols:
  - `EmulationExecutor` (class, line 15) `class EmulationExecutor`
  - `__init__` (method, line 18) `def __init__(self, runner)`
  - `runner` (method, line 22) `def runner(self)`
  - `emulate` (method, line 30) `def emulate(self, target, techniques, playbook, platform, lhost, per_technique, include_manual, dry_run, executor...`
- Depends on: [`modules/emulation_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/emulation_runner.py)
- Imported by: [`modules/emulation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/emulation/__init__.py), [`modules/emulation/facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/emulation/facade.py)

## modules/emulation/facade.py
- Doc: Single source of truth for adversarial-emulation workflows.
- Layer: utility
- Language: py
- Symbols:
  - `EmulationService` (class, line 21) `class EmulationService`
  - `get_service` (function, line 222) `def get_service()`
  - `__init__` (method, line 24) `def __init__(self, operations, planner, coverage, executor, config)`
  - `config` (method, line 43) `def config(self)`
  - `operations` (method, line 51) `def operations(self)`
  - `planner` (method, line 59) `def planner(self, api_key)`
  - `coverage` (method, line 68) `def coverage(self)`
  - `executor` (method, line 77) `def executor(self)`
  - `create_operation` (method, line 89) `def create_operation(self, name, target, apt_name, description)`
  - `plan_operation` (method, line 93) `def plan_operation(self, op_id, playbook_yaml_path)`
  - `start_operation` (method, line 100) `def start_operation(self, op_id, executor)`
  - `pause_operation` (method, line 104) `def pause_operation(self, op_id)`
  - `resume_operation` (method, line 108) `def resume_operation(self, op_id)`
  - `stop_operation` (method, line 112) `def stop_operation(self, op_id)`
  - `status` (method, line 116) `def status(self, op_id)`
  - `report` (method, line 120) `def report(self, op_id)`
  - `timeline` (method, line 124) `def timeline(self, op_id)`
  - `list_operations` (method, line 128) `def list_operations(self)`
  - `matrix` (method, line 136) `def matrix(self)`
  - `technique_status` (method, line 140) `def technique_status(self, technique_id)`
  - `next_candidates` (method, line 144) `def next_candidates(self, target, max_candidates, api_key)`
  - `risk_allowed` (method, line 148) `def risk_allowed(self, risk)`
  - `step` (method, line 157) `def step(self, target, platform, lhost, executor, dry_run, api_key)`
- Depends on: [`modules/emulation/executor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/emulation/executor.py), [`modules/operation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/operation.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/planner.py), [`modules/ttp_coverage.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ttp_coverage.py)
- Imported by: [`cli/commands/caldera.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/caldera.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/pwn.py), [`lazyc2/blueprints/emulation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/emulation.py), [`modules/emulation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/emulation/__init__.py), [`modules/selection/emulation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/emulation.py), [`tests/test_emulation_facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_emulation_facade.py), [`tests/test_emulation_selector.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_emulation_selector.py)

## modules/emulation/frontier.py
- Doc: Per-target intent queue and dependency-safe todo sequence.
- Layer: utility
- Language: py
- Symbols:
  - `TodoItem` (class, line 18) `class TodoItem`
  - `TodoList` (class, line 26) `class TodoList`
  - `Frontier` (class, line 71) `class Frontier`
  - `__init__` (method, line 34) `def __init__(self)`
  - `todo_add` (method, line 38) `def todo_add(self, name, requires)`
  - `todo_done` (method, line 44) `def todo_done(self, name)`
  - `next_ready` (method, line 55) `def next_ready(self)`
  - `blocks` (method, line 63) `def blocks(self, tactic)`
  - `__init__` (method, line 80) `def __init__(self, planner, todos)`
  - `todos` (method, line 89) `def todos(self)`
  - `tried` (method, line 94) `def tried(self)`
  - `refill` (method, line 98) `def refill(self, target, max_intents)`
  - `pop` (method, line 117) `def pop(self)`
  - `__len__` (method, line 126) `def __len__(self)`
- Depends on: [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/planner.py)
- Imported by: [`modules/emulation/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/emulation/__init__.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/planner.py), [`tests/test_emulation_facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_emulation_facade.py)

## modules/emulation/paths.py
- Doc: Single path resolution for the emulation subsystem.
- Layer: utility
- Language: py
- Symbols:
  - `_configured` (function, line 18) `def _configured(key, env, default)`
  - `operations_dir` (function, line 43) `def operations_dir(create)`
  - `ttp_state_path` (function, line 58) `def ttp_state_path()`
- Depends on: [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py)
- Imported by: [`modules/operation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/operation.py), [`modules/ttp_coverage.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/ttp_coverage.py)

## modules/emulation/predicates.py
- Doc: Declarative technique requirements over observed facts.
- Layer: utility
- Language: py
- Symbols:
  - `Requirement` (class, line 29) `class Requirement`
  - `RequirementSet` (class, line 100) `class RequirementSet`
  - `requirements_from_config` (function, line 120) `def requirements_from_config(raw)`
  - `from_dict` (method, line 43) `def from_dict(cls, data)`
  - `evaluate` (method, line 61) `def evaluate(self, facts)`
  - `missing` (method, line 77) `def missing(self, facts)`
  - `to_dict` (method, line 94) `def to_dict(self)`
  - `get` (method, line 105) `def get(self, technique_id)`
  - `evaluate` (method, line 109) `def evaluate(self, technique_id, facts)`
  - `missing` (method, line 114) `def missing(self, technique_id, facts)`
- Imported by: [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/planner.py), [`tests/test_emulation_facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_emulation_facade.py)
