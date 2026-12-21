# scripts: claims

*Community 17 | 3 files | cohesion 1.00*

## Definition

This community groups 3 file(s) rooted at `scripts` with dominant language py (cohesion 1.00). Central symbols: `TestCapabilityClaims`, `TestConfigRouteInvariant`, `TestSocketInvariants`, `_decorator_names`, `_first_match`, `_matrix_rows`, `_socket_handlers`, `check_matrix_contract`. Core file: [`tests/test_capability_honesty.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py) (21 symbols). Documented purpose: Capability-claim lint: no superlative without linked evidence.  The README is the project's contract with operators and reviewers. A claim such as "the first C2.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`core/claims.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py) | py | utility | 6 | yes |
| [`scripts/check_claims.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/check_claims.py) | py | utility | 1 | yes |
| [`tests/test_capability_honesty.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py) | py | testing | 21 | yes |

## Key Symbols

- `find_unbacked_claims` (function, [`core/claims.py:51`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py#L51)) `def find_unbacked_claims(text)` - Return every superlative or absolute-evasion claim lacking evidence.
- `find_absolute_claims` (function, [`core/claims.py:94`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py#L94)) `def find_absolute_claims(text)` - Return only absolute-evasion claims, even when a generic link follows.
- `_first_match` (function, [`core/claims.py:107`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py#L107)) `def _first_match(patterns, line)` - Return the first regex match in ``line`` or an empty string.
- `check_matrix_paths` (function, [`core/claims.py:116`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py#L116)) `def check_matrix_paths(text, exists)` - Return backticked file references in the matrix that do not exist.
- `_matrix_rows` (function, [`core/claims.py:137`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py#L137)) `def _matrix_rows(text)` - Return ``(line, cells)`` for every data row of a markdown table.
- `check_matrix_contract` (function, [`core/claims.py:153`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py#L153)) `def check_matrix_contract(text, exists)` - Return native capability rows lacking an existing detection artefact.
- `main` (function, [`scripts/check_claims.py:30`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/check_claims.py#L30)) `def main(argv)` - Run the lint and return the process exit code.
- `_decorator_names` (function, [`tests/test_capability_honesty.py:19`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L19)) `def _decorator_names(node)`
- `_socket_handlers` (function, [`tests/test_capability_honesty.py:29`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L29)) `def _socket_handlers(path)`
- `TestSocketInvariants` (class, [`tests/test_capability_honesty.py:46`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L46)) `class TestSocketInvariants`
- `test_every_socket_handler_requires_login_and_mfa` (method, [`tests/test_capability_honesty.py:47`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L47)) `def test_every_socket_handler_requires_login_and_mfa(self)`
- `TestConfigRouteInvariant` (class, [`tests/test_capability_honesty.py:57`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L57)) `class TestConfigRouteInvariant`
- `test_config_json_requires_authentication` (method, [`tests/test_capability_honesty.py:58`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L58)) `def test_config_json_requires_authentication(self)`
- `TestCapabilityClaims` (class, [`tests/test_capability_honesty.py:66`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L66)) `class TestCapabilityClaims`
- `test_readme_has_no_unbacked_superlative` (method, [`tests/test_capability_honesty.py:67`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L67)) `def test_readme_has_no_unbacked_superlative(self)`
- `test_comparison_has_no_unbacked_superlative` (method, [`tests/test_capability_honesty.py:71`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L71)) `def test_comparison_has_no_unbacked_superlative(self)`
- `test_matrix_paths_exist` (method, [`tests/test_capability_honesty.py:75`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L75)) `def test_matrix_paths_exist(self)`
- `test_native_capabilities_have_detection` (method, [`tests/test_capability_honesty.py:79`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L79)) `def test_native_capabilities_have_detection(self)`
- `test_contract_flags_native_without_detection` (method, [`tests/test_capability_honesty.py:83`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L83)) `def test_contract_flags_native_without_detection(self)`
- `test_lint_flags_a_bare_claim` (method, [`tests/test_capability_honesty.py:92`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L92)) `def test_lint_flags_a_bare_claim(self)`
- `test_lint_accepts_linked_evidence` (method, [`tests/test_capability_honesty.py:96`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L96)) `def test_lint_accepts_linked_evidence(self)`
- `test_lint_flags_absolute_claim_even_with_generic_link` (method, [`tests/test_capability_honesty.py:99`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L99)) `def test_lint_flags_absolute_claim_even_with_generic_link(self)`
- `test_lint_flags_every_absolute_evasion_phrase` (method, [`tests/test_capability_honesty.py:104`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L104)) `def test_lint_flags_every_absolute_evasion_phrase(self)`
- `test_lint_accepts_matrix_citation_for_absolute_claim` (method, [`tests/test_capability_honesty.py:116`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L116)) `def test_lint_accepts_matrix_citation_for_absolute_claim(self)`
- `test_lint_accepts_explicit_waiver_for_absolute_claim` (method, [`tests/test_capability_honesty.py:120`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L120)) `def test_lint_accepts_explicit_waiver_for_absolute_claim(self)`
- `test_public_docs_have_no_absolute_evasion_claim` (method, [`tests/test_capability_honesty.py:123`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L123)) `def test_public_docs_have_no_absolute_evasion_claim(self)`
- `test_public_docs_have_no_unbacked_claims` (method, [`tests/test_capability_honesty.py:128`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L128)) `def test_public_docs_have_no_unbacked_claims(self)`
- `test_public_claim_docs_all_exist` (method, [`tests/test_capability_honesty.py:133`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py#L133)) `def test_public_claim_docs_all_exist(self)`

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

- [`core/claims.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py)
- [`scripts/check_claims.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/check_claims.py)
- [`tests/test_capability_honesty.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_capability_honesty.py)
