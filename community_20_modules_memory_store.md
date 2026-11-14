# modules: memory_store

*Community 20 | 3 files | cohesion 1.00*

## Definition

This community groups 3 file(s) rooted at `modules` with dominant language py (cohesion 1.00). Central symbols: `EmbeddingError`, `MemoryEntry`, `MemoryStore`, `SQLiteBackend`, `StorageBackend`, `TestHashingEmbedder`, `TestMemoryStoreHybrid`, `TestVectorSQLiteBackend`. Core file: [`modules/memory_store.py`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py) (38 symbols). Documented purpose: Hashing-trick text embeddings for episodic memory recall.  Zero-dependency semantic search: every command + output + findings block is mapped onto a sparse 512-.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/memory_embeddings.py`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_embeddings.py) | py | utility | 7 | yes |
| [`modules/memory_store.py`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py) | py | data_access | 38 | yes |
| [`tests/test_memory_semantics.py`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/tests/test_memory_semantics.py) | py | testing | 14 | yes |

## Key Symbols

- `EmbeddingError` (class, [`modules/memory_embeddings.py:30`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_embeddings.py#L30)) `class EmbeddingError(ValueError)` - Raised when callers pass unusable text to the embedder.
- `_fnv1a` (function, [`modules/memory_embeddings.py:34`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_embeddings.py#L34)) `def _fnv1a(data)`
- `_tokens` (function, [`modules/memory_embeddings.py:41`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_embeddings.py#L41)) `def _tokens(text)`
- `embed` (function, [`modules/memory_embeddings.py:50`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_embeddings.py#L50)) `def embed(text)` - Map text to a normalised 512-float histogram BLOB.
- `cosine` (function, [`modules/memory_embeddings.py:75`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_embeddings.py#L75)) `def cosine(a, b)` - Cosine similarity of two embedding BLOBs; legacy/partial input -> 0.0.
- `semantic_top_k` (function, [`modules/memory_embeddings.py:85`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_embeddings.py#L85)) `def semantic_top_k(query, candidates, top_k)` - Rank candidate (id, embedding) pairs against the query.
- `as_floats` (function, [`modules/memory_embeddings.py:109`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_embeddings.py#L109)) `def as_floats(blob)` - Decode a BLOB into a mutable float array (diagnostics/tests).
- `MemoryEntry` (class, [`modules/memory_store.py:84`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L84)) `class MemoryEntry`
- `StorageBackend` (class, [`modules/memory_store.py:97`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L97)) `class StorageBackend(ABC)`
- `save` (method, [`modules/memory_store.py:99`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L99)) `def save(self, entry)`
- `search` (method, [`modules/memory_store.py:102`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L102)) `def search(self, query, top_k)`
- `by_host` (method, [`modules/memory_store.py:105`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L105)) `def by_host(self, host, top_k)`
- `by_service` (method, [`modules/memory_store.py:108`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L108)) `def by_service(self, service, top_k)`
- `all_entries` (method, [`modules/memory_store.py:111`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L111)) `def all_entries(self, limit)`
- `close` (method, [`modules/memory_store.py:114`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L114)) `def close(self)`
- `_row_to_entry` (function, [`modules/memory_store.py:117`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L117)) `def _row_to_entry(row)`
- `SQLiteBackend` (class, [`modules/memory_store.py:132`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L132)) `class SQLiteBackend(StorageBackend)`
- `__init__` (method, [`modules/memory_store.py:133`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L133)) `def __init__(self, db_path)`
- `_connect` (method, [`modules/memory_store.py:139`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L139)) `def _connect(self)`
- `save` (method, [`modules/memory_store.py:148`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L148)) `def save(self, entry)`
- `_fetch` (method, [`modules/memory_store.py:175`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L175)) `def _fetch(self, sql, params)`
- `search` (method, [`modules/memory_store.py:180`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L180)) `def search(self, query, top_k)`
- `by_host` (method, [`modules/memory_store.py:192`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L192)) `def by_host(self, host, top_k)`
- `by_service` (method, [`modules/memory_store.py:203`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L203)) `def by_service(self, service, top_k)`
- `all_entries` (method, [`modules/memory_store.py:215`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L215)) `def all_entries(self, limit)`
- `stats_raw` (method, [`modules/memory_store.py:225`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L225)) `def stats_raw(self)`
- `close` (method, [`modules/memory_store.py:232`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L232)) `def close(self)`
- `MemoryStore` (class, [`modules/memory_store.py:237`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L237)) `class MemoryStore`
- `__init__` (method, [`modules/memory_store.py:240`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L240)) `def __init__(self, backend)`
- `remember` (method, [`modules/memory_store.py:243`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py#L243)) `def remember(self, session_id, host, tool, command, output, findings, success)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 3
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in modules: memory_store changed?
- Should modules: memory_store be split, given cohesion 1.00?

## Sources

- [`modules/memory_embeddings.py`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_embeddings.py)
- [`modules/memory_store.py`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/modules/memory_store.py)
- [`tests/test_memory_semantics.py`](https://github.com/grisuno/LazyOwn/blob/b03f8662db72299089df901340d9ba71ab2b92c5/tests/test_memory_semantics.py)
