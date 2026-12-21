# modules: external_sync

*Community 21 | 2 files | cohesion 1.00*

## Definition

This community groups 2 file(s) rooted at `modules` with dominant language py (cohesion 1.00). Central symbols: `_git`, `_make_local_repo`, `broken_copytree`, `canonical_dest`, `clone_source`, `ensure_git_available`, `fake_clone`, `main`. Core file: [`modules/external_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py) (16 symbols). Documented purpose: Sync the external attack-intelligence repositories the framework consumes.  Clones each registered source into a temporary staging directory, removes every ``.g.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/external_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py) | py | utility | 16 | yes |
| [`tests/test_external_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py) | py | testing | 12 | yes |

## Key Symbols

- `repo_root` (function, [`modules/external_sync.py:62`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L62)) `def repo_root()` - Return the LazyOwn repository root derived from this file location.
- `canonical_dest` (function, [`modules/external_sync.py:71`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L71)) `def canonical_dest(subdir)` - Return the canonical external destination for a source.
- `run` (function, [`modules/external_sync.py:83`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L83)) `def run(argv, cwd)` - Run a subprocess capturing output as text without raising.
- `ensure_git_available` (function, [`modules/external_sync.py:96`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L96)) `def ensure_git_available()` - Abort with a clear message when the git binary is missing.
- `clone_source` (function, [`modules/external_sync.py:107`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L107)) `def clone_source(repo, staging, ref)` - Shallow-clone the source repository into the staging directory.
- `strip_git_traces` (function, [`modules/external_sync.py:160`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L160)) `def strip_git_traces(tree)` - Remove every .git file or directory under the staged tree.
- `validate_tree` (function, [`modules/external_sync.py:179`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L179)) `def validate_tree(tree, spec)` - Validate that the staged tree holds the expected artefacts.
- `normalize_repo` (function, [`modules/external_sync.py:207`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L207)) `def normalize_repo(url)` - Return a comparable form of a git URL (trailing slash and .git dropped).
- `provenance_path` (function, [`modules/external_sync.py:212`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L212)) `def provenance_path(dest)` - Return the provenance manifest path for a canonical destination.
- `read_provenance` (function, [`modules/external_sync.py:217`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L217)) `def read_provenance(dest)` - Read a provenance manifest, returning an empty mapping when unusable.
- `write_provenance` (function, [`modules/external_sync.py:226`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L226)) `def write_provenance(dest, payload)` - Write a provenance manifest into the staged destination tree.
- `replace_dest` (function, [`modules/external_sync.py:232`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L232)) `def replace_dest(src, dest, expected, provenance)` - Atomically replace the destination with the staged tree contents.
- `remote_head` (function, [`modules/external_sync.py:278`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L278)) `def remote_head(repo)` - Return the upstream HEAD commit, or an empty string when unreachable.
- `refresh_existing_clone` (function, [`modules/external_sync.py:286`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L286)) `def refresh_existing_clone(path, repo)` - Skip a re-clone when the provenance manifest pins the upstream HEAD.
- `sync_source` (function, [`modules/external_sync.py:322`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L322)) `def sync_source(name, refresh_existing, pin)` - Sync one registered source into its canonical destination.
- `main` (function, [`modules/external_sync.py:359`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py#L359)) `def main()` - Sync every registered source or the explicitly requested ones.
- `_git` (function, [`tests/test_external_sync.py:24`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py#L24)) `def _git(repo)`
- `_make_local_repo` (function, [`tests/test_external_sync.py:29`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py#L29)) `def _make_local_repo(path, content)`
- `test_validate_tree_recurses_into_technique_directories` (function, [`tests/test_external_sync.py:42`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py#L42)) `def test_validate_tree_recurses_into_technique_directories(tmp_path)`
- `test_validate_mitre_requires_stix_bundles_not_root_index` (function, [`tests/test_external_sync.py:49`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py#L49)) `def test_validate_mitre_requires_stix_bundles_not_root_index(tmp_path)`
- `test_replace_dest_swaps_by_rename_and_persists_provenance` (function, [`tests/test_external_sync.py:62`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py#L62)) `def test_replace_dest_swaps_by_rename_and_persists_provenance(tmp_path)`
- `test_replace_dest_failure_keeps_old_destination` (function, [`tests/test_external_sync.py:78`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py#L78)) `def test_replace_dest_failure_keeps_old_destination(tmp_path, monkeypatch)`
- `broken_copytree` (function, [`tests/test_external_sync.py:85`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py#L85)) `def broken_copytree(_src, _dest)`
- `test_refresh_existing_clone_uses_manifest_not_dot_git` (function, [`tests/test_external_sync.py:95`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py#L95)) `def test_refresh_existing_clone_uses_manifest_not_dot_git(tmp_path, monkeypatch)`
- `test_clone_source_pins_a_full_commit` (function, [`tests/test_external_sync.py:108`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py#L108)) `def test_clone_source_pins_a_full_commit(tmp_path)`
- `test_clone_source_rejects_arg_injection_in_ref` (function, [`tests/test_external_sync.py:125`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py#L125)) `def test_clone_source_rejects_arg_injection_in_ref(tmp_path)`
- `test_sync_source_writes_manifest_and_refresh_honours_pin` (function, [`tests/test_external_sync.py:130`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py#L130)) `def test_sync_source_writes_manifest_and_refresh_honours_pin(tmp_path, monkeypat`
- `fake_clone` (function, [`tests/test_external_sync.py:134`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py#L134)) `def fake_clone(_repo, staging, ref)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 1
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in modules: external_sync changed?
- Should modules: external_sync be split, given cohesion 1.00?

## Sources

- [`modules/external_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/external_sync.py)
- [`tests/test_external_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_external_sync.py)
