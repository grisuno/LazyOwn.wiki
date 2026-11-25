# modules: detection_synthesizer

*Community 24 | 2 files | cohesion 1.00*

## Definition

This community groups 2 file(s) rooted at `modules` with dominant language py (cohesion 1.00). Central symbols: `ActionFingerprint`, `TestSaveRules`, `TestSigma`, `TestYara`, `_sig_tokens`, `_slug`, `_tactic_tags`, `as_dict`. Core file: [`tests/test_detection_synthesizer.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py) (14 symbols). Documented purpose: Detection rule synthesizer — offensive action to defensive rule.  Given an offensive action (command, MITRE technique, category), generates the matching Sigma l.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/detection_synthesizer.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/detection_synthesizer.py) | py | utility | 9 | yes |
| [`tests/test_detection_synthesizer.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py) | py | testing | 14 | yes |

## Key Symbols

- `ActionFingerprint` (class, [`modules/detection_synthesizer.py:55`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/detection_synthesizer.py#L55)) `class ActionFingerprint` - One offensive action with the metadata defenders can pivot on.
- `as_dict` (method, [`modules/detection_synthesizer.py:66`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/detection_synthesizer.py#L66)) `def as_dict(self)` - Return the JSON-serialisable fingerprint.
- `stable_rule_id` (function, [`modules/detection_synthesizer.py:79`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/detection_synthesizer.py#L79)) `def stable_rule_id(fingerprint, kind)` - Derive a deterministic UUIDv5 for a rule.
- `_sig_tokens` (function, [`modules/detection_synthesizer.py:93`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/detection_synthesizer.py#L93)) `def _sig_tokens(command)` - Pick the distinctive fragments of a command line.
- `_tactic_tags` (function, [`modules/detection_synthesizer.py:117`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/detection_synthesizer.py#L117)) `def _tactic_tags(category, technique_id)` - Map a kill-chain category to Sigma ``attack.*`` tags.
- `synthesize_sigma` (function, [`modules/detection_synthesizer.py:133`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/detection_synthesizer.py#L133)) `def synthesize_sigma(fingerprint)` - Render a Sigma rule for a process/network-detectable action.
- `synthesize_yara` (function, [`modules/detection_synthesizer.py:184`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/detection_synthesizer.py#L184)) `def synthesize_yara(fingerprint)` - Render a YARA rule for payload artifacts of an action.
- `save_rules` (function, [`modules/detection_synthesizer.py:228`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/detection_synthesizer.py#L228)) `def save_rules(fingerprint, install)` - Write the synthesized rules to disk.
- `_slug` (function, [`modules/detection_synthesizer.py:260`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/detection_synthesizer.py#L260)) `def _slug(name)` - Normalize a name into a filename-safe slug.
- `fingerprint` (function, [`tests/test_detection_synthesizer.py:20`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L20)) `def fingerprint()`
- `TestSigma` (class, [`tests/test_detection_synthesizer.py:31`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L31)) `class TestSigma`
- `test_yaml_parses_and_has_detection` (method, [`tests/test_detection_synthesizer.py:32`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L32)) `def test_yaml_parses_and_has_detection(self, fingerprint)`
- `test_deterministic_id` (method, [`tests/test_detection_synthesizer.py:39`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L39)) `def test_deterministic_id(self, fingerprint)`
- `test_technique_and_tactic_tags` (method, [`tests/test_detection_synthesizer.py:43`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L43)) `def test_technique_and_tactic_tags(self, fingerprint)`
- `test_unknown_category_falls_back_to_execution` (method, [`tests/test_detection_synthesizer.py:48`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L48)) `def test_unknown_category_falls_back_to_execution(self)`
- `test_flags_are_not_signature_tokens` (method, [`tests/test_detection_synthesizer.py:52`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L52)) `def test_flags_are_not_signature_tokens(self, fingerprint)`
- `TestYara` (class, [`tests/test_detection_synthesizer.py:57`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L57)) `class TestYara`
- `test_empty_without_artifacts` (method, [`tests/test_detection_synthesizer.py:58`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L58)) `def test_empty_without_artifacts(self)`
- `test_artifacts_become_strings` (method, [`tests/test_detection_synthesizer.py:62`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L62)) `def test_artifacts_become_strings(self, fingerprint)`
- `test_rule_name_is_identifier` (method, [`tests/test_detection_synthesizer.py:68`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L68)) `def test_rule_name_is_identifier(self)`
- `TestSaveRules` (class, [`tests/test_detection_synthesizer.py:74`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L74)) `class TestSaveRules`
- `test_writes_sigma_and_yara` (method, [`tests/test_detection_synthesizer.py:75`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L75)) `def test_writes_sigma_and_yara(self, tmp_path, monkeypatch)`
- `test_install_copies_to_kit` (method, [`tests/test_detection_synthesizer.py:84`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py#L84)) `def test_install_copies_to_kit(self, tmp_path, monkeypatch)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 1
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in modules: detection_synthesizer changed?
- Should modules: detection_synthesizer be split, given cohesion 1.00?

## Sources

- [`modules/detection_synthesizer.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/detection_synthesizer.py)
- [`tests/test_detection_synthesizer.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/tests/test_detection_synthesizer.py)
