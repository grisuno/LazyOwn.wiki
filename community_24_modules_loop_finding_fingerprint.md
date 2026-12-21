# modules/loop: finding_fingerprint

*Community 24 | 2 files | cohesion 1.00*

## Definition

This community groups 2 file(s) rooted at `modules/loop` with dominant language py (cohesion 1.00). Central symbols: `_asset_key`, `_endpoint_key`, `_normalize_path`, `_split_path`, `finding_fingerprint`, `group_findings`, `node_fingerprint`, `normalize_class`. Core file: [`modules/loop/finding_fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_fingerprint.py) (7 symbols). Documented purpose: Deterministic finding fingerprints from class, asset and endpoint axes.  Ported from the ARTEX idea (LazyOwn-native): a fingerprint exists only when three axes .

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/finding_fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_fingerprint.py) | py | utility | 7 | yes |
| [`modules/loop/finding_groups.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_groups.py) | py | utility | 2 | yes |

## Key Symbols

- `normalize_class` (function, [`modules/loop/finding_fingerprint.py:25`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_fingerprint.py#L25)) `def normalize_class(value)` - Normalize a vulnerability class/CWE token.
- `_asset_key` (function, [`modules/loop/finding_fingerprint.py:31`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_fingerprint.py#L31)) `def _asset_key(asset_ids, corpus)`
- `_normalize_path` (function, [`modules/loop/finding_fingerprint.py:52`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_fingerprint.py#L52)) `def _normalize_path(path)`
- `_split_path` (function, [`modules/loop/finding_fingerprint.py:61`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_fingerprint.py#L61)) `def _split_path(raw)`
- `_endpoint_key` (function, [`modules/loop/finding_fingerprint.py:68`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_fingerprint.py#L68)) `def _endpoint_key(corpus)`
- `finding_fingerprint` (function, [`modules/loop/finding_fingerprint.py:104`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_fingerprint.py#L104)) `def finding_fingerprint(vulnclass, text)` - Return a deterministic ``fp:<hex>`` fingerprint or empty string.
- `node_fingerprint` (function, [`modules/loop/finding_fingerprint.py:140`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_fingerprint.py#L140)) `def node_fingerprint(node)` - Return the stored or recomputed fingerprint for one finding node.
- `group_findings` (function, [`modules/loop/finding_groups.py:11`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_groups.py#L11)) `def group_findings(findings)` - Group finding nodes by fingerprint (or stable node fallback).
- `render` (function, [`modules/loop/finding_groups.py:47`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_groups.py#L47)) `def render(groups_payload, limit)` - Render grouped findings as compact lines.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 1
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in modules/loop: finding_fingerprint changed?
- Should modules/loop: finding_fingerprint be split, given cohesion 1.00?

## Sources

- [`modules/loop/finding_fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_fingerprint.py)
- [`modules/loop/finding_groups.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/finding_groups.py)
