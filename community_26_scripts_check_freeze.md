# scripts: check_freeze

*Community 26 | 2 files | cohesion 1.00*

## Definition

This community groups 2 file(s) rooted at `scripts` with dominant language py (cohesion 1.00). Central symbols: `_live_counts`, `main`, `test_freeze_gate_fails_when_surface_grows`, `test_freeze_gate_passes_on_current_tree`, `test_freeze_gate_update_rewrites_baseline`. Core file: [`tests/test_check_freeze.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_check_freeze.py) (3 symbols). Documented purpose: Freeze gate: fail when the framework surface grows during a freeze.  Reads the committed baseline in `[`scripts/freeze_baseline.json`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/freeze_baseline.json)` and the live counts (comma.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`scripts/check_freeze.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/check_freeze.py) | py | utility | 2 | yes |
| [`tests/test_check_freeze.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_check_freeze.py) | py | testing | 3 | yes |

## Key Symbols

- `_live_counts` (function, [`scripts/check_freeze.py:35`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/check_freeze.py#L35)) `def _live_counts()` - Compute the current surface counts.
- `main` (function, [`scripts/check_freeze.py:52`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/check_freeze.py#L52)) `def main()` - Run the freeze gate.
- `test_freeze_gate_passes_on_current_tree` (function, [`tests/test_check_freeze.py:12`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_check_freeze.py#L12)) `def test_freeze_gate_passes_on_current_tree()`
- `test_freeze_gate_fails_when_surface_grows` (function, [`tests/test_check_freeze.py:22`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_check_freeze.py#L22)) `def test_freeze_gate_fails_when_surface_grows(tmp_path, monkeypatch)`
- `test_freeze_gate_update_rewrites_baseline` (function, [`tests/test_check_freeze.py:36`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_check_freeze.py#L36)) `def test_freeze_gate_update_rewrites_baseline(tmp_path, monkeypatch)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 2
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in scripts: check_freeze changed?
- Should scripts: check_freeze be split, given cohesion 1.00?

## Sources

- [`scripts/check_freeze.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/check_freeze.py)
- [`tests/test_check_freeze.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_check_freeze.py)
