# scripts: claims

*Community 19 | 3 files | cohesion 1.00*

## Definition

This community groups 3 file(s) rooted at `scripts` with dominant language py (cohesion 1.00). Central symbols: `TestCapabilityClaims`, `TestConfigRouteInvariant`, `TestSocketInvariants`, `_decorator_names`, `_matrix_rows`, `_socket_handlers`, `check_matrix_contract`, `check_matrix_paths`. Core file: [`tests/test_capability_honesty.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py) (13 symbols). Documented purpose: Capability-claim lint: no superlative without linked evidence.  The README is the project's contract with operators and reviewers. A claim such as "the first C2.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/claims.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/claims.py) | py | utility | 4 | yes |
| [`scripts/check_claims.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_claims.py) | py | utility | 1 | yes |
| [`tests/test_capability_honesty.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py) | py | testing | 13 | yes |

## Key Symbols

- `find_unbacked_claims` (function, [`core/claims.py:26`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/claims.py#L26)) `def find_unbacked_claims(text)` - Return every superlative claim lacking same-line evidence.
- `check_matrix_paths` (function, [`core/claims.py:52`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/claims.py#L52)) `def check_matrix_paths(text, exists)` - Return backticked file references in the matrix that do not exist.
- `_matrix_rows` (function, [`core/claims.py:73`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/claims.py#L73)) `def _matrix_rows(text)` - Return ``(line, cells)`` for every data row of a markdown table.
- `check_matrix_contract` (function, [`core/claims.py:89`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/claims.py#L89)) `def check_matrix_contract(text, exists)` - Return native capability rows lacking an existing detection artefact.
- `main` (function, [`scripts/check_claims.py:25`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_claims.py#L25)) `def main(argv)` - Run the lint and return the process exit code.
- `_decorator_names` (function, [`tests/test_capability_honesty.py:13`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L13)) `def _decorator_names(node)`
- `_socket_handlers` (function, [`tests/test_capability_honesty.py:23`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L23)) `def _socket_handlers(path)`
- `TestSocketInvariants` (class, [`tests/test_capability_honesty.py:40`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L40)) `class TestSocketInvariants`
- `test_every_socket_handler_requires_login_and_mfa` (method, [`tests/test_capability_honesty.py:41`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L41)) `def test_every_socket_handler_requires_login_and_mfa(self)`
- `TestConfigRouteInvariant` (class, [`tests/test_capability_honesty.py:51`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L51)) `class TestConfigRouteInvariant`
- `test_config_json_requires_authentication` (method, [`tests/test_capability_honesty.py:52`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L52)) `def test_config_json_requires_authentication(self)`
- `TestCapabilityClaims` (class, [`tests/test_capability_honesty.py:60`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L60)) `class TestCapabilityClaims`
- `test_readme_has_no_unbacked_superlative` (method, [`tests/test_capability_honesty.py:61`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L61)) `def test_readme_has_no_unbacked_superlative(self)`
- `test_matrix_paths_exist` (method, [`tests/test_capability_honesty.py:65`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L65)) `def test_matrix_paths_exist(self)`
- `test_native_capabilities_have_detection` (method, [`tests/test_capability_honesty.py:69`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L69)) `def test_native_capabilities_have_detection(self)`
- `test_contract_flags_native_without_detection` (method, [`tests/test_capability_honesty.py:73`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L73)) `def test_contract_flags_native_without_detection(self)`
- `test_lint_flags_a_bare_claim` (method, [`tests/test_capability_honesty.py:83`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L83)) `def test_lint_flags_a_bare_claim(self)`
- `test_lint_accepts_linked_evidence` (method, [`tests/test_capability_honesty.py:87`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py#L87)) `def test_lint_accepts_linked_evidence(self)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 2
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in scripts: claims changed?
- Should scripts: claims be split, given cohesion 1.00?

## Sources

- [`core/claims.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/claims.py)
- [`scripts/check_claims.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_claims.py)
- [`tests/test_capability_honesty.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_capability_honesty.py)
