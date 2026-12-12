# Subsystem: traffic

## modules/traffic/__init__.py
- Layer: utility
- Language: py
- Imported by: [`tests/test_traffic_blob_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_traffic_blob_store.py)

## modules/traffic/blob_store.py
- Doc: Content-addressed blob storage for captured bodies.
- Layer: data_access
- Language: py
- Symbols:
  - `BlobIntegrityError` (class, line 21) `class BlobIntegrityError(Exception)`
  - `_digest` (function, line 25) `def _digest(data)`
  - `BlobStore` (class, line 29) `class BlobStore`
  - `__init__` (method, line 36) `def __init__(self, root)`
  - `_path_for` (method, line 44) `def _path_for(self, sha256)`
  - `put` (method, line 50) `def put(self, data)`
  - `get` (method, line 93) `def get(self, ref)`
  - `preview` (method, line 120) `def preview(self, ref, limit)`
  - `delete` (method, line 135) `def delete(self, sha256)`
- Imported by: [`modules/traffic_recorder.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/traffic_recorder.py)
