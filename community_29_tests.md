# tests

*Community 29 | 2 files | cohesion 1.00*

## Definition

This community groups 2 file(s) rooted at `tests` with dominant language py (cohesion 1.00). Central symbols: `check_law`, `module_slice`, `test_add_keeps_the_first_part`, `test_add_prefixes_later_parts`, `test_boundary_code_tail_stable`, `test_boundary_content_rules_appended_once`, `test_desktop_bof_empty`, `test_desktop_bof_linux`. Core file: [`tests/test_testme_laws.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py) (23 symbols). Documented purpose: Shared helpers to write testme laws over real LazyOwn module source.  A law extracts the verbatim source of the function under test from its module and hands it.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/_testme_laws.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/_testme_laws.py) | py | testing | 2 | yes |
| [`tests/test_testme_laws.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py) | py | testing | 23 | yes |

## Key Symbols

- `module_slice` (function, [`tests/_testme_laws.py:21`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/_testme_laws.py#L21)) `def module_slice(module_path)` - Return the verbatim source of the named top-level functions.
- `check_law` (function, [`tests/_testme_laws.py:69`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/_testme_laws.py#L69)) `def check_law(name, requires, ensures, proof, source, params)` - Verify one law against the real module source with the Lean kernel.
- `test_final_directive_states_final_round` (function, [`tests/test_testme_laws.py:30`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L30)) `def test_final_directive_states_final_round()` - The final-round directive always names the final round.
- `test_render_bootstrap_echo_header` (function, [`tests/test_testme_laws.py:41`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L41)) `def test_render_bootstrap_echo_header()` - The WS1 bootstrap batch always starts from the echo-off header.
- `test_render_bootstrap_provisions_ws1` (function, [`tests/test_testme_laws.py:52`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L52)) `def test_render_bootstrap_provisions_ws1()` - The WS1 bootstrap batch always runs the provisioning script.
- `test_human_size_bytes` (function, [`tests/test_testme_laws.py:63`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L63)) `def test_human_size_bytes()` - Sizes below one KiB render as the byte count.
- `test_human_size_kibibytes` (function, [`tests/test_testme_laws.py:74`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L74)) `def test_human_size_kibibytes()` - Sizes below one MiB render as whole KiB.
- `test_human_size_mibibytes` (function, [`tests/test_testme_laws.py:85`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L85)) `def test_human_size_mibibytes()` - Sizes of one MiB and above render as whole MiB.
- `test_add_keeps_the_first_part` (function, [`tests/test_testme_laws.py:96`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L96)) `def test_add_keeps_the_first_part()` - The first part is returned without the delimiter.
- `test_add_prefixes_later_parts` (function, [`tests/test_testme_laws.py:107`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L107)) `def test_add_prefixes_later_parts()` - Later parts get the delimiter in front.
- `test_desktop_bof_windows` (function, [`tests/test_testme_laws.py:118`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L118)) `def test_desktop_bof_windows()` - A windows beacon gets the Windows desktop BOF.
- `test_desktop_bof_linux` (function, [`tests/test_testme_laws.py:129`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L129)) `def test_desktop_bof_linux()` - Every non-windows platform gets the Linux desktop BOF.
- `test_desktop_bof_empty` (function, [`tests/test_testme_laws.py:140`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L140)) `def test_desktop_bof_empty()` - An empty platform defaults to the Linux desktop BOF.
- `test_merge_os_confident_wins` (function, [`tests/test_testme_laws.py:156`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L156)) `def test_merge_os_confident_wins()` - A confident new hint overrides the current one.
- `test_merge_os_keeps_current` (function, [`tests/test_testme_laws.py:168`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L168)) `def test_merge_os_keeps_current()` - An empty new hint keeps a confident current value.
- `test_merge_os_fills_unknown` (function, [`tests/test_testme_laws.py:180`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L180)) `def test_merge_os_fills_unknown()` - An empty current value adopts the new confident hint.
- `test_merge_os_unknown_stays` (function, [`tests/test_testme_laws.py:192`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L192)) `def test_merge_os_unknown_stays()` - Two empty hints stay unknown.
- `test_boundary_code_tail_stable` (function, [`tests/test_testme_laws.py:205`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L205)) `def test_boundary_code_tail_stable()` - The code-owned rule tail is exactly the module constant.
- `test_boundary_content_rules_appended_once` (function, [`tests/test_testme_laws.py:216`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L216)) `def test_boundary_content_rules_appended_once()` - Rules already present in the body are not appended twice.
- `test_detection_unknown_capability_empty` (function, [`tests/test_testme_laws.py:226`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L226)) `def test_detection_unknown_capability_empty()` - An unmapped capability has no detection artifact.
- `test_phase_labels_known_entries` (function, [`tests/test_testme_laws.py:237`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L237)) `def test_phase_labels_known_entries()` - The canonical phase labels for recon, privesc and c2.
- `test_plugin_tiers_constants` (function, [`tests/test_testme_laws.py:254`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L254)) `def test_plugin_tiers_constants()` - The tier constants are the documented strings.
- `test_plugin_tiers_manifest_wins` (function, [`tests/test_testme_laws.py:265`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L265)) `def test_plugin_tiers_manifest_wins()` - A manifest tier overrides the metadata tier.
- `test_plugin_tiers_metadata_without_manifest` (function, [`tests/test_testme_laws.py:276`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L276)) `def test_plugin_tiers_metadata_without_manifest()` - Without a manifest entry the metadata tier is used.
- `test_plugin_tiers_default_is_community` (function, [`tests/test_testme_laws.py:287`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py#L287)) `def test_plugin_tiers_default_is_community()` - An unknown plugin defaults to the community tier.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 1
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in tests changed?
- Should tests be split, given cohesion 1.00?

## Sources

- [`tests/_testme_laws.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/_testme_laws.py)
- [`tests/test_testme_laws.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_testme_laws.py)
