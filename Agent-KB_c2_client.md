# Subsystem: c2_client

## modules/c2_client/__init__.py
- Doc: Single HTTP client and TLS policy for CLI-to-C2 operator requests.
- Layer: infrastructure
- Language: py
- Symbols:
  - `C2TlsConfigError` (class, line 26) `class C2TlsConfigError(RuntimeError)`
  - `C2ClientConfig` (class, line 31) `class C2ClientConfig`
  - `resolve_tls_verify` (function, line 41) `def resolve_tls_verify(runtime_params)`
  - `C2Client` (class, line 101) `class C2Client`
  - `__init__` (method, line 104) `def __init__(self, config)`
  - `_url` (method, line 117) `def _url(self, path)`
  - `_rewind_files` (method, line 121) `def _rewind_files(files)`
  - `_retry_delay` (method, line 134) `def _retry_delay(attempt, response)`
  - `post` (method, line 146) `def post(self, path)`
  - `upload_file` (method, line 211) `def upload_file(self, file_path, client_id)`
- Imported by: [`cli/commands/c2_session.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/c2_session.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`tests/test_c2_client.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_client.py)

## modules/c2_client/credentials_sync.py
- Doc: Credential-file adoption helper for the CLI-to-C2 connection.
- Layer: infrastructure
- Language: py
- Symbols:
  - `sync_credentials_from_file` (function, line 10) `def sync_credentials_from_file(base_dir)`
- Imported by: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py)
