# Subsystem: lazymode

## sdk/lazymode/__init__.py
- Doc: lazymode: programmatic (code-mode) execution over the LazyOwn SDK.
- Layer: utility
- Language: py
- Depends on: [`sdk/lazymode/index.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/lazymode/index.py)
- Imported by: [`modules/lazymode_playbook.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazymode_playbook.py), [`modules/loop/worker_lazymode.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_lazymode.py), [`skills/mcp_tools/lazymode_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/lazymode_exec.py), [`skills/mcp_tools/lazymode_search.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/lazymode_search.py), [`tests/test_lazymode_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazymode_runner.py), [`tests/test_loop_codemode_repair.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_codemode_repair.py), [`tests/test_loop_lazymode_first.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_lazymode_first.py), [`tests/test_t0027_regressions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_t0027_regressions.py)

## sdk/lazymode/_bootstrap.py
- Doc: Subprocess entry point that runs one lazymode Python script.
- Layer: infrastructure
- Language: py
- Symbols:
  - `_bounded` (function, line 30) `def _bounded(text)`
  - `_jsonable` (function, line 50) `def _jsonable(value)`
  - `_emit` (function, line 66) `def _emit(envelope)`
  - `main` (function, line 77) `def main(argv)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`sdk/facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/facade.py)

## sdk/lazymode/index.py
- Doc: Discoverable index of the lazymode SDK surface.
- Layer: utility
- Language: py
- Symbols:
  - `_entry` (function, line 21) `def _entry(path, member)`
  - `build_index` (function, line 40) `def build_index()`
  - `search` (function, line 66) `def search(query, limit)`
  - `score` (function, line 82) `def score(entry)`
- Depends on: [`sdk/facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/facade.py)
- Imported by: [`sdk/lazymode/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/sdk/lazymode/__init__.py)
