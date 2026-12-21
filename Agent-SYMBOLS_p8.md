# Symbols (page 8 of 69)
Previous: [SYMBOLS_p7.md](Agent-SYMBOLS_p7)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `remember_key` | function | [`core/c2_keyring.py:294`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/c2_keyring.py#L294) | `def remember_key(key, sessions_dir)` |
| `_first_match` | function | [`core/claims.py:107`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py#L107) | `def _first_match(patterns, line)` |
| `_matrix_rows` | function | [`core/claims.py:137`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py#L137) | `def _matrix_rows(text)` |
| `check_matrix_contract` | function | [`core/claims.py:153`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py#L153) | `def check_matrix_contract(text, exists)` |
| `check_matrix_paths` | function | [`core/claims.py:116`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py#L116) | `def check_matrix_paths(text, exists)` |
| `find_absolute_claims` | function | [`core/claims.py:94`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py#L94) | `def find_absolute_claims(text)` |
| `find_unbacked_claims` | function | [`core/claims.py:51`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/claims.py#L51) | `def find_unbacked_claims(text)` |
| `clear_cli_session` | function | [`core/cli_session.py:68`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cli_session.py#L68) | `def clear_cli_session()` |
| `current_operator` | function | [`core/cli_session.py:40`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cli_session.py#L40) | `def current_operator()` |
| `read_cli_session` | function | [`core/cli_session.py:24`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cli_session.py#L24) | `def read_cli_session()` |
| `write_cli_session_raw` | function | [`core/cli_session.py:52`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cli_session.py#L52) | `def write_cli_session_raw(data)` |
| `_check_host` | function | [`core/command_scope.py:210`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py#L210) | `def _check_host(host)` |
| `_clean_url` | function | [`core/command_scope.py:89`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py#L89) | `def _clean_url(raw)` |
| `command_scope_refusal` | function | [`core/command_scope.py:141`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py#L141) | `def command_scope_refusal(command, check_host, check_network)` |
| `extract_scope_targets` | function | [`core/command_scope.py:94`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py#L94) | `def extract_scope_targets(command)` |
| `operator_side_values` | function | [`core/command_scope.py:47`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py#L47) | `def operator_side_values(command)` |
| `payload_scope_refusal` | function | [`core/command_scope.py:179`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/command_scope.py#L179) | `def payload_scope_refusal(command)` |
| `Config` | class | [`core/config.py:213`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L213) | `class Config` |
| `__getattr__` | method | [`core/config.py:235`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L235) | `def __getattr__(self, name)` |
| `__getitem__` | method | [`core/config.py:238`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L238) | `def __getitem__(self, key)` |
| `__init__` | method | [`core/config.py:226`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L226) | `def __init__(self, config_dict, sessions_dir)` |
| `_apply_env_overrides` | function | [`core/config.py:77`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L77) | `def _apply_env_overrides(payload)` |
| `_calling_frame` | function | [`core/config.py:175`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L175) | `def _calling_frame()` |
| `_coerce_env_value` | function | [`core/config.py:110`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L110) | `def _coerce_env_value(raw, existing)` |
| `_collect_validation_warnings` | function | [`core/config.py:189`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L189) | `def _collect_validation_warnings(payload)` |
| `_env_only_keys` | function | [`core/config.py:504`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L504) | `def _env_only_keys(payload, previous)` |
| `_load_raw_payload` | function | [`core/config.py:353`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L353) | `def _load_raw_payload(path)` |
| `_log_config_change` | function | [`core/config.py:153`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L153) | `def _log_config_change(key, old_value, new_value)` |
| `_mask_if_sensitive` | function | [`core/config.py:135`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L135) | `def _mask_if_sensitive(key, value)` |
| `_migrate_keys` | function | [`core/config.py:256`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L256) | `def _migrate_keys(config_dict)` |
| `_payload_write_lock` | function | [`core/config.py:468`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L468) | `def _payload_write_lock(target)` |
| `_rat_key_is_valid` | function | [`core/config.py:629`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L629) | `def _rat_key_is_valid(value)` |
| `_rescue_foreign_owned_payload` | function | [`core/config.py:312`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L312) | `def _rescue_foreign_owned_payload(target)` |
| `as_params` | method | [`core/config.py:241`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L241) | `def as_params(self)` |
| `ensure_rat_key` | function | [`core/config.py:642`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L642) | `def ensure_rat_key(config_obj)` |
| `load_and_validate` | function | [`core/config.py:416`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L416) | `def load_and_validate(path)` |
| `load_payload` | function | [`core/config.py:382`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L382) | `def load_payload(path)` |
| `overridden_keys` | method | [`core/config.py:251`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L251) | `def overridden_keys(self)` |
| `resolve_aes_key` | function | [`core/config.py:268`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L268) | `def resolve_aes_key(config_dict)` |
| `save_payload` | function | [`core/config.py:533`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py#L533) | `def save_payload(payload, path)` |
| `_emit` | function | [`core/console.py:208`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py#L208) | `def _emit(line)` |
| `_paint` | function | [`core/console.py:114`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py#L114) | `def _paint(code, text)` |
| `_sanitize` | function | [`core/console.py:93`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py#L93) | `def _sanitize(text)` |
| `colors_enabled` | function | [`core/console.py:98`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py#L98) | `def colors_enabled()` |
| `ensure_blocking_stdio` | function | [`core/console.py:161`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py#L161) | `def ensure_blocking_stdio()` |
| `format_line` | function | [`core/console.py:121`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py#L121) | `def format_line(prefix, message, glyph)` |
| `print_error` | function | [`core/console.py:137`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py#L137) | `def print_error(error)` |
| `print_msg` | function | [`core/console.py:143`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py#L143) | `def print_msg(msg)` |
| `print_succ` | function | [`core/console.py:155`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py#L155) | `def print_succ(msg)` |
| `print_warn` | function | [`core/console.py:149`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py#L149) | `def print_warn(warn)` |
| `write_stdout` | function | [`core/console.py:180`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py#L180) | `def write_stdout(text)` |
| `CredentialVaultError` | class | [`core/credential_vault.py:38`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L38) | `class CredentialVaultError(RuntimeError)` |
| `_get_aes_key` | function | [`core/credential_vault.py:84`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L84) | `def _get_aes_key(payload)` |
| `_unseal_keys` | function | [`core/credential_vault.py:226`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L226) | `def _unseal_keys(key)` |
| `check_dangerous_defaults` | function | [`core/credential_vault.py:68`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L68) | `def check_dangerous_defaults(payload)` |
| `generate_secure_defaults` | function | [`core/credential_vault.py:365`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L365) | `def generate_secure_defaults()` |
| `is_sealed_value` | function | [`core/credential_vault.py:142`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L142) | `def is_sealed_value(value)` |
| `read_credentials_file` | function | [`core/credential_vault.py:154`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L154) | `def read_credentials_file(path, repair)` |
| `rotate_aes_key` | function | [`core/credential_vault.py:336`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L336) | `def rotate_aes_key(payload, current_key)` |
| `seal_payload` | function | [`core/credential_vault.py:291`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L291) | `def seal_payload(payload, key)` |
| `seal_value` | function | [`core/credential_vault.py:98`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L98) | `def seal_value(plaintext, key)` |
| `unseal_payload` | function | [`core/credential_vault.py:314`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L314) | `def unseal_payload(payload, key)` |
| `unseal_soft` | function | [`core/credential_vault.py:198`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L198) | `def unseal_soft(sealed, key)` |
| `unseal_strict` | function | [`core/credential_vault.py:256`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L256) | `def unseal_strict(sealed, key)` |
| `unseal_value` | function | [`core/credential_vault.py:117`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/credential_vault.py#L117) | `def unseal_value(sealed, key)` |
| `AESdecrypt` | function | [`core/crypto.py:458`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L458) | `def AESdecrypt(data, key)` |
| `AESencrypt` | function | [`core/crypto.py:434`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L434) | `def AESencrypt(plaintext, key)` |
| `_ensure_secret_backup` | function | [`core/crypto.py:74`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L74) | `def _ensure_secret_backup(secret_path, value)` |
| `_keyring_secret` | function | [`core/crypto.py:171`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L171) | `def _keyring_secret(create)` |
| `_read_secret_file` | function | [`core/crypto.py:47`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L47) | `def _read_secret_file(path)` |
| `_warn_once` | function | [`core/crypto.py:39`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L39) | `def _warn_once(tag, message)` |
| `_write_secret_file` | function | [`core/crypto.py:59`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L59) | `def _write_secret_file(path, value)` |
| `candidate_master_passwords` | function | [`core/crypto.py:268`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L268) | `def candidate_master_passwords(sessions_dir)` |
| `derive_key` | function | [`core/crypto.py:342`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L342) | `def derive_key(password, salt)` |
| `derive_key_legacy` | function | [`core/crypto.py:373`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L373) | `def derive_key_legacy(password, salt)` |
| `dropFile` | function | [`core/crypto.py:490`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L490) | `def dropFile(key, ciphertext)` |
| `generate_salt` | function | [`core/crypto.py:330`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L330) | `def generate_salt(length)` |
| `generate_xor_key` | function | [`core/crypto.py:420`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L420) | `def generate_xor_key(length)` |
| `legacy_master_password` | function | [`core/crypto.py:311`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L311) | `def legacy_master_password(operator)` |
| `machine_secret` | function | [`core/crypto.py:85`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L85) | `def machine_secret(sessions_dir, create)` |
| `resolve_master_password` | function | [`core/crypto.py:208`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L208) | `def resolve_master_password(sessions_dir)` |
| `xor_encrypt_decrypt` | function | [`core/crypto.py:404`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/crypto.py#L404) | `def xor_encrypt_decrypt(data, key)` |
| `extract_cve_ids` | function | [`core/cve_ids.py:42`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py#L42) | `def extract_cve_ids(text)` |
| `is_cve_id` | function | [`core/cve_ids.py:30`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py#L30) | `def is_cve_id(value)` |
| `normalize_cve` | function | [`core/cve_ids.py:17`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py#L17) | `def normalize_cve(value)` |
| `_runner` | function | [`core/deadline.py:28`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/deadline.py#L28) | `def _runner()` |
| `bounded_call` | function | [`core/deadline.py:16`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/deadline.py#L16) | `def bounded_call(call, timeout_sec)` |
| `clear_cache` | function | [`core/defaults.py:46`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/defaults.py#L46) | `def clear_cache()` |
| `common_wordlists` | function | [`core/defaults.py:92`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/defaults.py#L92) | `def common_wordlists()` |
| `default_lport` | function | [`core/defaults.py:65`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/defaults.py#L65) | `def default_lport()` |
| `default_rport` | function | [`core/defaults.py:74`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/defaults.py#L74) | `def default_rport()` |
| `get` | function | [`core/defaults.py:51`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/defaults.py#L51) | `def get(section, key, default)` |
| `load_defaults` | function | [`core/defaults.py:23`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/defaults.py#L23) | `def load_defaults(path)` |
| `rockyou_wordlist` | function | [`core/defaults.py:83`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/defaults.py#L83) | `def rockyou_wordlist()` |
| `sessions_dir` | function | [`core/defaults.py:102`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/defaults.py#L102) | `def sessions_dir()` |
| `DependencyReport` | class | [`core/dependencies.py:268`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L268) | `class DependencyReport` |
| `DependencySpec` | class | [`core/dependencies.py:66`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L66) | `class DependencySpec` |
| `DependencyStatus` | class | [`core/dependencies.py:253`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L253) | `class DependencyStatus` |
| `MissingDependencyError` | class | [`core/dependencies.py:37`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L37) | `class MissingDependencyError(ImportError)` |
| `_DeferredImport` | class | [`core/dependencies.py:101`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L101) | `class _DeferredImport` |
| `__bool__` | method | [`core/dependencies.py:152`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L152) | `def __bool__(self)` |
| `__call__` | method | [`core/dependencies.py:136`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L136) | `def __call__(self)` |
| `__getattr__` | method | [`core/dependencies.py:132`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L132) | `def __getattr__(self, _name)` |
| `__getitem__` | method | [`core/dependencies.py:140`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L140) | `def __getitem__(self, _key)` |
| `__init__` | method | [`core/dependencies.py:45`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L45) | `def __init__(self, import_name, pip_package, feature)` |
| `__init__` | method | [`core/dependencies.py:115`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L115) | `def __init__(self, spec)` |
| `__iter__` | method | [`core/dependencies.py:144`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L144) | `def __iter__(self)` |
| `__len__` | method | [`core/dependencies.py:148`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L148) | `def __len__(self)` |
| `_raise` | method | [`core/dependencies.py:123`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L123) | `def _raise(self)` |
| `_spec_for` | function | [`core/dependencies.py:157`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L157) | `def _spec_for(import_name, pip_package, feature)` |
| `collect_dependency_report` | function | [`core/dependencies.py:312`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L312) | `def collect_dependency_report()` |
| `format_report` | function | [`core/dependencies.py:323`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L323) | `def format_report(report)` |
| `main` | function | [`core/dependencies.py:368`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L368) | `def main()` |
| `missing` | method | [`core/dependencies.py:278`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L278) | `def missing(self)` |
| `ok` | method | [`core/dependencies.py:283`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L283) | `def ok(self)` |
| `optional_attr` | function | [`core/dependencies.py:209`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L209) | `def optional_attr(import_name, attr)` |
| `optional_import` | function | [`core/dependencies.py:183`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L183) | `def optional_import(import_name)` |
| `probe_python_dependency` | function | [`core/dependencies.py:288`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/dependencies.py#L288) | `def probe_python_dependency(spec)` |
| `ErrorAdvice` | class | [`core/error_advice.py:27`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/error_advice.py#L27) | `class ErrorAdvice` |
| `ErrorAdviceConfig` | class | [`core/error_advice.py:16`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/error_advice.py#L16) | `class ErrorAdviceConfig` |
| `docs_url` | method | [`core/error_advice.py:35`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/error_advice.py#L35) | `def docs_url(self, config)` |
| `get_advice` | function | [`core/error_advice.py:74`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/error_advice.py#L74) | `def get_advice(key)` |
| `render_advice` | function | [`core/error_advice.py:86`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/error_advice.py#L86) | `def render_advice(key, config)` |
| `AuthError` | class | [`core/errors.py:96`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L96) | `class AuthError(LazyOwnError)` |
| `ConfigError` | class | [`core/errors.py:82`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L82) | `class ConfigError(LazyOwnError)` |
| `DatabaseError` | class | [`core/errors.py:117`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L117) | `class DatabaseError(LazyOwnError)` |
| `ErrorCode` | class | [`core/errors.py:14`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L14) | `class ErrorCode(IntEnum)` |
| `LazyOwnError` | class | [`core/errors.py:62`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L62) | `class LazyOwnError(Exception)` |
| `NetworkError` | class | [`core/errors.py:124`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L124) | `class NetworkError(LazyOwnError)` |
| `PayloadError` | class | [`core/errors.py:110`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L110) | `class PayloadError(LazyOwnError)` |
| `PermissionError` | class | [`core/errors.py:131`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L131) | `class PermissionError(LazyOwnError)` |
| `SecurityViolation` | class | [`core/errors.py:10`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L10) | `class SecurityViolation(PermissionError)` |
| `TargetError` | class | [`core/errors.py:89`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L89) | `class TargetError(LazyOwnError)` |
| `ToolError` | class | [`core/errors.py:103`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L103) | `class ToolError(LazyOwnError)` |
| `ValidationError` | class | [`core/errors.py:138`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L138) | `class ValidationError(LazyOwnError)` |
| `__init__` | method | [`core/errors.py:65`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L65) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:85`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L85) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:92`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L92) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:99`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L99) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:106`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L106) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:113`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L113) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:120`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L120) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:127`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L127) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:134`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L134) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:141`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L141) | `def __init__(self, message, error_code)` |
| `__str__` | method | [`core/errors.py:78`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L78) | `def __str__(self)` |
| `to_dict` | method | [`core/errors.py:70`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/errors.py#L70) | `def to_dict(self)` |
| `defused_xml_parse` | function | [`core/hardening.py:281`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py#L281) | `def defused_xml_parse(source)` |
| `reject_option_injection` | function | [`core/hardening.py:99`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py#L99) | `def reject_option_injection(argv)` |
| `safe_clipboard_copy` | function | [`core/hardening.py:197`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py#L197) | `def safe_clipboard_copy(content)` |
| `safe_subprocess_run` | function | [`core/hardening.py:140`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py#L140) | `def safe_subprocess_run(argv)` |
| `terminal_env` | function | [`core/hardening.py:118`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py#L118) | `def terminal_env(base)` |
| `validate_host` | function | [`core/hardening.py:261`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py#L261) | `def validate_host(host)` |
| `validate_network_cidr` | function | [`core/hardening.py:233`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py#L233) | `def validate_network_cidr(cidr)` |
| `validate_port_spec` | function | [`core/hardening.py:245`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py#L245) | `def validate_port_spec(ports)` |
| `history_path` | function | [`core/history.py:27`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/history.py#L27) | `def history_path()` |
| `read_history` | function | [`core/history.py:45`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/history.py#L45) | `def read_history(path, max_entries)` |
| `hostname_match` | function | [`core/host_policy.py:179`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py#L179) | `def hostname_match(target, entry)` |
| `is_engagement_target` | function | [`core/host_policy.py:112`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py#L112) | `def is_engagement_target(value)` |
| `is_file_like` | function | [`core/host_policy.py:94`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py#L94) | `def is_file_like(value)` |
| `is_valid_cidr` | function | [`core/host_policy.py:53`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py#L53) | `def is_valid_cidr(value)` |
| `is_valid_host` | function | [`core/host_policy.py:69`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py#L69) | `def is_valid_host(value)` |
| `is_world_host` | function | [`core/host_policy.py:136`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py#L136) | `def is_world_host(value)` |
| `network_in_scope` | function | [`core/host_policy.py:238`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py#L238) | `def network_in_scope(network, entries)` |
| `parse_network` | function | [`core/host_policy.py:164`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py#L164) | `def parse_network(value)` |
| `rejects_shell_meta` | function | [`core/host_policy.py:41`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py#L41) | `def rejects_shell_meta(value)` |
| `target_in_scope` | function | [`core/host_policy.py:198`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/host_policy.py#L198) | `def target_in_scope(target, entries)` |
| `_LabTLSAdapter` | class | [`core/http.py:19`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L19) | `class _LabTLSAdapter(HTTPAdapter)` |
| `__init__` | method | [`core/http.py:27`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L27) | `def __init__(self, ssl_context)` |
| `display_news` | function | [`core/http.py:278`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L278) | `def display_news(titles, links, scores)` |
| `exploitalert` | function | [`core/http.py:186`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L186) | `def exploitalert(content)` |
| `generate_http_req` | function | [`core/http.py:98`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L98) | `def generate_http_req(host, port, uri, custom_header, cmd)` |
| `get_banner` | function | [`core/http.py:130`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L130) | `def get_banner(host, port)` |
| `get_command` | function | [`core/http.py:149`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L149) | `def get_command(url, lhost)` |
| `init_poolmanager` | method | [`core/http.py:36`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L36) | `def init_poolmanager(self)` |
| `inject_payloads` | function | [`core/http.py:291`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L291) | `def inject_payloads(urls, payload_url, request_timeout)` |
| `lab_tolerant_get` | function | [`core/http.py:85`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L85) | `def lab_tolerant_get(url)` |
| `lab_tolerant_request` | function | [`core/http.py:47`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L47) | `def lab_tolerant_request(method, url)` |
| `nvddb` | function | [`core/http.py:223`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L223) | `def nvddb(content)` |
| `packetstormsecurity` | function | [`core/http.py:205`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L205) | `def packetstormsecurity(content)` |
| `scrape_news` | function | [`core/http.py:254`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L254) | `def scrape_news()` |
| `send_command` | function | [`core/http.py:167`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/http.py#L167) | `def send_command(cmd, url, lhost)` |
| `BudgetConfig` | class | [`core/llm_budget.py:103`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L103) | `class BudgetConfig` |
| `BudgetExceeded` | class | [`core/llm_budget.py:54`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L54) | `class BudgetExceeded(RuntimeError)` |
| `BudgetGuard` | class | [`core/llm_budget.py:310`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L310) | `class BudgetGuard` |
| `BudgetLedger` | class | [`core/llm_budget.py:176`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L176) | `class BudgetLedger` |
| `BudgetedBackend` | class | [`core/llm_budget.py:408`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L408) | `class BudgetedBackend` |
| `LLMBackendLike` | class | [`core/llm_budget.py:58`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L58) | `class LLMBackendLike(Protocol)` |
| `LedgerEntry` | class | [`core/llm_budget.py:132`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L132) | `class LedgerEntry` |
| `ModelPrice` | class | [`core/llm_budget.py:69`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L69) | `class ModelPrice` |
| `TokenEstimator` | class | [`core/llm_budget.py:268`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L268) | `class TokenEstimator` |
| `__init__` | method | [`core/llm_budget.py:278`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L278) | `def __init__(self, encoding_name)` |
| `__init__` | method | [`core/llm_budget.py:319`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L319) | `def __init__(self, config, estimator, ledger)` |
| `__init__` | method | [`core/llm_budget.py:417`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L417) | `def __init__(self, inner, guard, model)` |
| `_coerce_bool` | function | [`core/llm_budget.py:476`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L476) | `def _coerce_bool(value, default)` |
| `_coerce_positive_float` | function | [`core/llm_budget.py:520`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L520) | `def _coerce_positive_float(value, default)` |
| `_coerce_positive_int` | function | [`core/llm_budget.py:536`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L536) | `def _coerce_positive_int(value, default)` |
| `_coerce_price_table` | function | [`core/llm_budget.py:496`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L496) | `def _coerce_price_table(value)` |
| `_empty_state` | method | [`core/llm_budget.py:189`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L189) | `def _empty_state(self)` |
| `_has_required_methods` | function | [`core/llm_budget.py:642`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L642) | `def _has_required_methods(backend)` |
| `_load` | method | [`core/llm_budget.py:193`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L193) | `def _load(self)` |
| `_load_encoding` | method | [`core/llm_budget.py:283`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L283) | `def _load_encoding(encoding_name)` |
| `_now_iso` | function | [`core/llm_budget.py:163`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L163) | `def _now_iso(now)` |
| `_save` | method | [`core/llm_budget.py:215`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L215) | `def _save(self, state)` |
| `_state` | method | [`core/llm_budget.py:226`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L226) | `def _state(self)` |
| `_today_utc` | function | [`core/llm_budget.py:150`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L150) | `def _today_utc(now)` |
| `calls_today` | method | [`core/llm_budget.py:256`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L256) | `def calls_today(self)` |
| `complete` | method | [`core/llm_budget.py:65`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L65) | `def complete(self, system, user, max_tokens, temperature)` |
| `complete` | method | [`core/llm_budget.py:435`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L435) | `def complete(self, system, user, max_tokens, temperature)` |
| `count` | method | [`core/llm_budget.py:292`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L292) | `def count(self, text)` |
| `default_model_prices` | function | [`core/llm_budget.py:442`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L442) | `def default_model_prices()` |
| `default_sessions_dir` | function | [`core/llm_budget.py:461`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L461) | `def default_sessions_dir()` |
| `estimate_and_check` | method | [`core/llm_budget.py:356`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L356) | `def estimate_and_check(self, prompt, model, output_tokens)` |
| `estimate_cost` | method | [`core/llm_budget.py:343`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L343) | `def estimate_cost(self, model, input_tokens, output_tokens)` |
| `format_budget_status` | function | [`core/llm_budget.py:616`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L616) | `def format_budget_status(config, ledger)` |
| `from_mapping` | method | [`core/llm_budget.py:81`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L81) | `def from_mapping(cls, data)` |
| `generate` | method | [`core/llm_budget.py:61`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L61) | `def generate(self, prompt)` |
| `generate` | method | [`core/llm_budget.py:422`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L422) | `def generate(self, prompt)` |
| `load_budget_config` | function | [`core/llm_budget.py:552`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L552) | `def load_budget_config(payload, sessions_dir)` |
| `price_for` | method | [`core/llm_budget.py:329`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L329) | `def price_for(self, model)` |
| `read_budget_status` | function | [`core/llm_budget.py:585`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L585) | `def read_budget_status(payload, sessions_dir)` |
| `record` | method | [`core/llm_budget.py:232`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L232) | `def record(self, entry)` |
| `reset` | method | [`core/llm_budget.py:261`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L261) | `def reset(self)` |
| `spent_today` | method | [`core/llm_budget.py:251`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L251) | `def spent_today(self)` |
| `stream_generate` | method | [`core/llm_budget.py:63`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L63) | `def stream_generate(self, prompt)` |
| `stream_generate` | method | [`core/llm_budget.py:430`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L430) | `def stream_generate(self, prompt)` |
| `wrap_backend_with_budget` | function | [`core/llm_budget.py:657`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_budget.py#L657) | `def wrap_backend_with_budget(backend, config, estimator, model, ledger)` |
| `KeyPool` | class | [`core/llm_key_pool.py:67`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L67) | `class KeyPool` |
| `__init__` | method | [`core/llm_key_pool.py:76`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L76) | `def __init__(self, cooldown_sec)` |
| `_dedupe` | function | [`core/llm_key_pool.py:55`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L55) | `def _dedupe(keys)` |
| `_is_real_key` | function | [`core/llm_key_pool.py:39`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L39) | `def _is_real_key(value)` |
| `_pool_entries` | function | [`core/llm_key_pool.py:179`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L179) | `def _pool_entries(raw)` |
| `available` | method | [`core/llm_key_pool.py:163`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L163) | `def available(self, backend, now)` |
| `build_from_config` | function | [`core/llm_key_pool.py:208`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L208) | `def build_from_config(config, pool)` |
| `get_key_pool` | function | [`core/llm_key_pool.py:238`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L238) | `def get_key_pool()` |
| `has_pool` | method | [`core/llm_key_pool.py:107`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L107) | `def has_pool(self, backend)` |
| `mark_exhausted` | method | [`core/llm_key_pool.py:149`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L149) | `def mark_exhausted(self, backend, key, now)` |
| `next_key` | method | [`core/llm_key_pool.py:117`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L117) | `def next_key(self, backend, now)` |
| `note_quota_error` | function | [`core/llm_key_pool.py:274`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L274) | `def note_quota_error(backend, key)` |
| `refresh_from_config` | function | [`core/llm_key_pool.py:243`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L243) | `def refresh_from_config(config)` |
| `reset` | method | [`core/llm_key_pool.py:171`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L171) | `def reset(self)` |
| `resolve_pooled_key` | function | [`core/llm_key_pool.py:249`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L249) | `def resolve_pooled_key(backend, config, fallback)` |
| `set_keys` | method | [`core/llm_key_pool.py:88`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L88) | `def set_keys(self, backend, keys)` |
| `size` | method | [`core/llm_key_pool.py:112`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/llm_key_pool.py#L112) | `def size(self, backend)` |
| `MasqueradeProfile` | class | [`core/masquerade_profiles.py:113`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L113) | `class MasqueradeProfile` |
| `http_date` | function | [`core/masquerade_profiles.py:308`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L308) | `def http_date(when)` |
| `profile_names` | function | [`core/masquerade_profiles.py:230`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L230) | `def profile_names()` |
| `profile_summary` | function | [`core/masquerade_profiles.py:460`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L460) | `def profile_summary(profile)` |
| `render_error_body` | function | [`core/masquerade_profiles.py:290`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L290) | `def render_error_body(profile, status)` |
| `render_raw_response` | function | [`core/masquerade_profiles.py:332`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L332) | `def render_raw_response(profile, status, extra_headers, body, when, head_only)` |
| `resolve_profile` | function | [`core/masquerade_profiles.py:214`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L214) | `def resolve_profile(name)` |
| `server_ssl_context` | function | [`core/masquerade_profiles.py:381`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L381) | `def server_ssl_context(profile, certfile, keyfile)` |
| `shape_headers` | function | [`core/masquerade_profiles.py:235`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L235) | `def shape_headers(profile, headers, keep_handled)` |
| `ssl_cipher_list` | function | [`core/masquerade_profiles.py:436`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L436) | `def ssl_cipher_list(profile)` |
| `status_text` | function | [`core/masquerade_profiles.py:327`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L327) | `def status_text(status)` |
| `strips_server` | method | [`core/masquerade_profiles.py:147`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L147) | `def strips_server(self)` |
| `tls_min_version` | function | [`core/masquerade_profiles.py:448`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/masquerade_profiles.py#L448) | `def tls_min_version(profile)` |
| `create_arp_packet` | function | [`core/network.py:34`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/network.py#L34) | `def create_arp_packet(src_mac, src_ip, dst_ip, dst_mac)` |
| `get_banner` | function | [`core/network.py:135`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/network.py#L135) | `def get_banner(ip, port)` |
| `get_network_info` | function | [`core/network.py:155`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/network.py#L155) | `def get_network_info()` |
| `get_open_ports` | function | [`core/network.py:106`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/network.py#L106) | `def get_open_ports()` |
| `is_port_in_use` | function | [`core/network.py:121`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/network.py#L121) | `def is_port_in_use(port, host)` |
| `parse_ip_mac` | function | [`core/network.py:19`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/network.py#L19) | `def parse_ip_mac(input_string)` |
| `parse_proc_net_file` | function | [`core/network.py:79`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/network.py#L79) | `def parse_proc_net_file(file_path)` |
| `send_packet` | function | [`core/network.py:67`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/network.py#L67) | `def send_packet(packet, iface)` |
| `OperatorParam` | class | [`core/param_registry.py:116`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L116) | `class OperatorParam` |
| `_entry_to_param` | function | [`core/param_registry.py:206`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L206) | `def _entry_to_param(name, entry)` |
| `_write` | function | [`core/param_registry.py:484`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L484) | `def _write(entries, root)` |
| `apply_to_schema` | function | [`core/param_registry.py:439`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L439) | `def apply_to_schema(root)` |
| `as_entry` | method | [`core/param_registry.py:135`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L135) | `def as_entry(self)` |
| `create_param` | function | [`core/param_registry.py:293`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L293) | `def create_param(name, kind, default, description, category, root)` |
| `delete_param` | function | [`core/param_registry.py:389`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L389) | `def delete_param(name, root)` |
| `effective_value` | function | [`core/param_registry.py:189`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L189) | `def effective_value(entry)` |
| `list_params` | function | [`core/param_registry.py:258`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L258) | `def list_params(root, include_builtin, keyword)` |
| `load_entries` | function | [`core/param_registry.py:228`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L228) | `def load_entries(root)` |
| `normalise_kind` | function | [`core/param_registry.py:174`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L174) | `def normalise_kind(kind)` |
| `operator_specs` | function | [`core/param_registry.py:427`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L427) | `def operator_specs(root)` |
| `param_value` | function | [`core/param_registry.py:413`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L413) | `def param_value(name, root)` |
| `registry_path` | function | [`core/param_registry.py:160`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L160) | `def registry_path(root)` |
| `sync_shell_params` | function | [`core/param_registry.py:461`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L461) | `def sync_shell_params(shell, root)` |
| `to_spec` | method | [`core/param_registry.py:144`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L144) | `def to_spec(self)` |
| `update_param` | function | [`core/param_registry.py:343`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/param_registry.py#L343) | `def update_param(name, default, description, kind, category, root)` |
| `strip_ansi` | function | [`core/parsers.py:15`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/parsers.py#L15) | `def strip_ansi(text)` |
| `_open_flags` | function | [`core/paths.py:225`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py#L225) | `def _open_flags(mode)` |
| `is_safe_dir_path` | function | [`core/paths.py:153`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py#L153) | `def is_safe_dir_path(raw)` |
| `is_safe_path_segment` | function | [`core/paths.py:132`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py#L132) | `def is_safe_path_segment(segment)` |
| `is_safe_yaml_name` | function | [`core/paths.py:179`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py#L179) | `def is_safe_yaml_name(name)` |
| `realpath_contained` | function | [`core/paths.py:58`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py#L58) | `def realpath_contained(user_path, base_dir)` |
| `realpath_within_base` | function | [`core/paths.py:31`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py#L31) | `def realpath_within_base(base_dir, user_path)` |
| `safe_join_under` | function | [`core/paths.py:198`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py#L198) | `def safe_join_under(base_dir, user_path)` |
| `safe_open_under` | function | [`core/paths.py:249`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py#L249) | `def safe_open_under(base_dir, user_path, mode)` |
| `safe_path_join` | function | [`core/paths.py:82`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py#L82) | `def safe_path_join(base_dir, user_path)` |
| `sanitize_filename` | function | [`core/paths.py:270`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py#L270) | `def sanitize_filename(filename, max_length)` |
| `validate_upstream_path` | function | [`core/paths.py:103`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/paths.py#L103) | `def validate_upstream_path(path)` |
| `FieldKind` | class | [`core/payload_schema.py:96`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L96) | `class FieldKind(StrEnum)` |
| `FieldSpec` | class | [`core/payload_schema.py:124`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L124) | `class FieldSpec` |
| `Severity` | class | [`core/payload_schema.py:115`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L115) | `class Severity(StrEnum)` |
| `ValidationIssue` | class | [`core/payload_schema.py:166`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L166) | `class ValidationIssue` |
| `_coerce_bool` | function | [`core/payload_schema.py:426`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L426) | `def _coerce_bool(raw)` |
| `_coerce_int` | function | [`core/payload_schema.py:411`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L411) | `def _coerce_int(raw)` |
| `_coerce_list` | function | [`core/payload_schema.py:334`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L334) | `def _coerce_list(raw)` |
| `_load_operator_specs` | function | [`core/payload_schema.py:3107`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L3107) | `def _load_operator_specs()` |
| `_spec` | function | [`core/payload_schema.py:446`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L446) | `def _spec(name, kind, default, description)` |
| `_validate_bool` | function | [`core/payload_schema.py:219`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L219) | `def _validate_bool(value)` |
| `_validate_c2_tls_verify` | function | [`core/payload_schema.py:371`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L371) | `def _validate_c2_tls_verify(value)` |
| `_validate_fraction` | function | [`core/payload_schema.py:352`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L352) | `def _validate_fraction(value)` |
| `_validate_hex` | function | [`core/payload_schema.py:283`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L283) | `def _validate_hex(value)` |
| `_validate_hostname` | function | [`core/payload_schema.py:244`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L244) | `def _validate_hostname(value)` |
| `_validate_int` | function | [`core/payload_schema.py:195`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L195) | `def _validate_int(value)` |
| `_validate_interface` | function | [`core/payload_schema.py:270`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L270) | `def _validate_interface(value)` |
| `_validate_ip` | function | [`core/payload_schema.py:236`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L236) | `def _validate_ip(value)` |
| `_validate_json_blob` | function | [`core/payload_schema.py:297`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L297) | `def _validate_json_blob(value)` |
| `_validate_list` | function | [`core/payload_schema.py:309`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L309) | `def _validate_list(value)` |
| `_validate_opaque` | function | [`core/payload_schema.py:348`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L348) | `def _validate_opaque(_value)` |
| `_validate_os_id` | function | [`core/payload_schema.py:291`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L291) | `def _validate_os_id(value)` |
| `_validate_path` | function | [`core/payload_schema.py:264`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L264) | `def _validate_path(value)` |
| `_validate_port` | function | [`core/payload_schema.py:209`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L209) | `def _validate_port(value)` |
| `_validate_string` | function | [`core/payload_schema.py:189`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L189) | `def _validate_string(value)` |
| `_validate_url` | function | [`core/payload_schema.py:256`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L256) | `def _validate_url(value)` |
| `_value_preview` | function | [`core/payload_schema.py:278`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L278) | `def _value_preview(value, limit)` |
| `categories` | function | [`core/payload_schema.py:3095`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L3095) | `def categories()` |
| `coerce_value` | function | [`core/payload_schema.py:2937`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L2937) | `def coerce_value(key, raw)` |
| `default_payload` | function | [`core/payload_schema.py:3087`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L3087) | `def default_payload()` |
| `field_for` | function | [`core/payload_schema.py:2932`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L2932) | `def field_for(key)` |
| `format_issue` | function | [`core/payload_schema.py:3069`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L3069) | `def format_issue(issue)` |
| `register_specs` | function | [`core/payload_schema.py:2891`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L2891) | `def register_specs(specs)` |
| `unregister_specs` | function | [`core/payload_schema.py:2914`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L2914) | `def unregister_specs(keys)` |
| `validate_payload` | function | [`core/payload_schema.py:3034`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L3034) | `def validate_payload(payload)` |
| `validate_value` | function | [`core/payload_schema.py:2960`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/payload_schema.py#L2960) | `def validate_value(key, value)` |
| `_drain_stderr` | function | [`core/process.py:200`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L200) | `def _drain_stderr()` |
| `_notify_command_observers` | function | [`core/process.py:261`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L261) | `def _notify_command_observers(command, exit_code)` |
| `_print_run_command_status` | function | [`core/process.py:124`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L124) | `def _print_run_command_status(command, elapsed, exit_code)` |
| `_record` | function | [`core/process.py:195`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L195) | `def _record(line)` |
| `_unsubscribe` | function | [`core/process.py:251`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L251) | `def _unsubscribe()` |
| `activate_server` | function | [`core/process.py:295`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L295) | `def activate_server(httpd, url, lhost)` |
| `check_go_tool_installed` | function | [`core/process.py:34`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L34) | `def check_go_tool_installed(tool_name)` |
| `check_sudo` | function | [`core/process.py:97`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L97) | `def check_sudo()` |
| `ensure_tmux_session` | function | [`core/process.py:277`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L277) | `def ensure_tmux_session(session_name)` |
| `handle_multiple_rhosts` | function | [`core/process.py:68`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L68) | `def handle_multiple_rhosts(func)` |
| `is_binary_present` | function | [`core/process.py:54`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L54) | `def is_binary_present(binary_name)` |
| `is_package_installed` | function | [`core/process.py:108`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L108) | `def is_package_installed(package_name)` |
| `register_command_observer` | function | [`core/process.py:235`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L235) | `def register_command_observer(observer)` |
| `run_command` | function | [`core/process.py:148`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L148) | `def run_command(command, timeout)` |
| `wrapper` | function | [`core/process.py:82`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/process.py#L82) | `def wrapper(self)` |
| `active_profile` | function | [`core/profiles.py:40`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/profiles.py#L40) | `def active_profile()` |
| `is_light` | function | [`core/profiles.py:59`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/profiles.py#L59) | `def is_light()` |
| `specs_for_profile` | function | [`core/profiles.py:64`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/profiles.py#L64) | `def specs_for_profile(specs)` |
| `_load_prompt_payload` | function | [`core/prompt.py:17`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/prompt.py#L17) | `def _load_prompt_payload()` |
| `copy2clip` | function | [`core/prompt.py:109`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/prompt.py#L109) | `def copy2clip(text)` |
| `get_git_info` | function | [`core/prompt.py:35`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/prompt.py#L35) | `def get_git_info()` |
| `get_kernel` | function | [`core/prompt.py:68`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/prompt.py#L68) | `def get_kernel()` |
| `get_local_ips` | function | [`core/prompt.py:87`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/prompt.py#L87) | `def get_local_ips()` |
| `get_terminal_size` | function | [`core/prompt.py:78`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/prompt.py#L78) | `def get_terminal_size()` |
| `get_venv_info` | function | [`core/prompt.py:60`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/prompt.py#L60) | `def get_venv_info()` |
| `getprompt` | function | [`core/prompt.py:127`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/prompt.py#L127) | `def getprompt()` |
| `BridgeCatalog` | class | [`core/protocols.py:63`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L63) | `class BridgeCatalog(Protocol)` |
| `C2Channel` | class | [`core/protocols.py:100`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L100) | `class C2Channel(Protocol)` |
| `C2Message` | class | [`core/protocols.py:85`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L85) | `class C2Message` |
| `LLMBackend` | class | [`core/protocols.py:38`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L38) | `class LLMBackend(Protocol)` |
| `MemoryStore` | class | [`core/protocols.py:52`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L52) | `class MemoryStore(Protocol)` |
| `OutcomeEvaluator` | class | [`core/protocols.py:71`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L71) | `class OutcomeEvaluator(Protocol)` |
| `Selector` | class | [`core/protocols.py:18`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L18) | `class Selector(Protocol)` |
| `complete` | method | [`core/protocols.py:41`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L41) | `def complete(self, system, user, max_tokens, temperature)` |
| `evaluate` | method | [`core/protocols.py:74`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L74) | `def evaluate(self, command, output, target, phase)` |
| `filter` | method | [`core/protocols.py:66`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L66) | `def filter(self, phase, os_id)` |
| `get` | method | [`core/protocols.py:57`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L57) | `def get(self, key, default)` |
| `poll` | method | [`core/protocols.py:113`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L113) | `def poll(self)` |
| `put` | method | [`core/protocols.py:55`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L55) | `def put(self, key, value)` |
| `search` | method | [`core/protocols.py:59`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L59) | `def search(self, query, k)` |
| `send` | method | [`core/protocols.py:110`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L110) | `def send(self, text)` |
| `suggest` | method | [`core/protocols.py:28`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/protocols.py#L28) | `def suggest(self, target, phase, context)` |
| `get_console` | function | [`core/safe_console.py:42`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_console.py#L42) | `def get_console()` |
| `milestone_glyph` | function | [`core/safe_console.py:57`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_console.py#L57) | `def milestone_glyph(state)` |
| `panel_box` | function | [`core/safe_console.py:52`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_console.py#L52) | `def panel_box()` |
| `progress_bar` | function | [`core/safe_console.py:67`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_console.py#L67) | `def progress_bar(ratio, width)` |
| `supports_unicode` | function | [`core/safe_console.py:33`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_console.py#L33) | `def supports_unicode()` |
| `CommandInjectionError` | class | [`core/safe_exec.py:67`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L67) | `class CommandInjectionError(PermissionError)` |
| `UrlValidationError` | class | [`core/safe_exec.py:71`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L71) | `class UrlValidationError(PermissionError)` |
| `_communicate_group_managed` | function | [`core/safe_exec.py:202`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L202) | `def _communicate_group_managed(process, timeout, input_data, group)` |
| `_drain_pipe` | function | [`core/safe_exec.py:162`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L162) | `def _drain_pipe(stream, deadline)` |
| `_kill_process_tree` | function | [`core/safe_exec.py:129`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L129) | `def _kill_process_tree(process, group)` |
| `_new_session_enabled` | function | [`core/safe_exec.py:37`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L37) | `def _new_session_enabled()` |
| `needs_shell` | function | [`core/safe_exec.py:75`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L75) | `def needs_shell(command)` |
| `resolve_shell_policy` | function | [`core/safe_exec.py:311`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L311) | `def resolve_shell_policy(command)` |
| `safe_clear_screen` | function | [`core/safe_exec.py:407`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L407) | `def safe_clear_screen()` |
| `safe_file_read` | function | [`core/safe_exec.py:536`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L536) | `def safe_file_read(path)` |
| `safe_find_tool` | function | [`core/safe_exec.py:520`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L520) | `def safe_find_tool(name)` |
| `safe_git_clone` | function | [`core/safe_exec.py:449`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L449) | `def safe_git_clone(repo_url, target_dir)` |
| `safe_ip_show` | function | [`core/safe_exec.py:483`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L483) | `def safe_ip_show(interface)` |
| `safe_run_argv` | function | [`core/safe_exec.py:242`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L242) | `def safe_run_argv(argv)` |
| `safe_run_shell` | function | [`core/safe_exec.py:349`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L349) | `def safe_run_shell(command)` |
| `safe_system` | function | [`core/safe_exec.py:92`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L92) | `def safe_system(command)` |
| `validate_url` | function | [`core/safe_exec.py:422`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py#L422) | `def validate_url(url)` |
| `filter_columns` | function | [`core/safe_import.py:32`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_import.py#L32) | `def filter_columns(src_columns, dest_columns)` |
| `is_safe_identifier` | function | [`core/safe_import.py:20`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_import.py#L20) | `def is_safe_identifier(name)` |
| `safe_copy_tree` | function | [`core/safe_import.py:93`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_import.py#L93) | `def safe_copy_tree(src, dest)` |
| `safe_extract_zip` | function | [`core/safe_import.py:51`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_import.py#L51) | `def safe_extract_zip(archive, dest)` |
| `SafeRunResult` | class | [`core/safe_subprocess.py:45`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_subprocess.py#L45) | `class SafeRunResult` |
| `SafeRunner` | class | [`core/safe_subprocess.py:61`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_subprocess.py#L61) | `class SafeRunner` |
| `ShellNotAllowedError` | class | [`core/safe_subprocess.py:40`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_subprocess.py#L40) | `class ShellNotAllowedError(PermissionError)` |
| `__init__` | method | [`core/safe_subprocess.py:77`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_subprocess.py#L77) | `def __init__(self, audit_log_path)` |
| `_audit` | method | [`core/safe_subprocess.py:189`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_subprocess.py#L189) | `def _audit(self, record)` |
| `run` | method | [`core/safe_subprocess.py:86`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_subprocess.py#L86) | `def run(self, argv)` |
| `run_shell` | method | [`core/safe_subprocess.py:118`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_subprocess.py#L118) | `def run_shell(self, command)` |
| `TaskScheduler` | class | [`core/scheduler.py:50`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L50) | `class TaskScheduler` |
| `_TaskInfo` | class | [`core/scheduler.py:41`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L41) | `class _TaskInfo` |
| `__init__` | method | [`core/scheduler.py:61`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L61) | `def __init__(self)` |
| `_cancel_internal` | method | [`core/scheduler.py:224`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L224) | `def _cancel_internal(self, name)` |
| `_run_once_wrapper` | method | [`core/scheduler.py:254`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L254) | `def _run_once_wrapper(self, name, func)` |
| `_run_stdlib_loop` | method | [`core/scheduler.py:268`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L268) | `def _run_stdlib_loop(self)` |
| `_schedule_recurring_stdlib` | method | [`core/scheduler.py:238`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L238) | `def _schedule_recurring_stdlib(self, info)` |
| `_wrapper` | function | [`core/scheduler.py:241`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L241) | `def _wrapper()` |
| `_wrapper` | function | [`core/scheduler.py:257`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L257) | `def _wrapper()` |
| `cancel_task` | method | [`core/scheduler.py:192`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L192) | `def cancel_task(self, name)` |
| `get_scheduler` | function | [`core/scheduler.py:285`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L285) | `def get_scheduler()` |
| `instance` | method | [`core/scheduler.py:73`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L73) | `def instance(cls)` |
| `list_tasks` | method | [`core/scheduler.py:205`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L205) | `def list_tasks(self)` |
| `schedule_once` | method | [`core/scheduler.py:157`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L157) | `def schedule_once(self, name, delay_seconds, func)` |
| `schedule_task` | method | [`core/scheduler.py:123`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L123) | `def schedule_task(self, name, interval_seconds, func)` |
| `start` | method | [`core/scheduler.py:81`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L81) | `def start(self)` |
| `stop` | method | [`core/scheduler.py:100`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scheduler.py#L100) | `def stop(self)` |
| `ScopeDecision` | class | [`core/scope_guard.py:125`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L125) | `class ScopeDecision` |
| `ScopeGuard` | class | [`core/scope_guard.py:314`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L314) | `class ScopeGuard` |
| `ScopeMode` | class | [`core/scope_guard.py:90`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L90) | `class ScopeMode(StrEnum)` |
| `__init__` | method | [`core/scope_guard.py:323`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L323) | `def __init__(self, scope_entries, mode, is_offensive, deny_entries)` |
| `_hostname_match` | function | [`core/scope_guard.py:209`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L209) | `def _hostname_match(target, entry)` |
| `_parse_ip` | function | [`core/scope_guard.py:195`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L195) | `def _parse_ip(value)` |
| `_parse_network` | function | [`core/scope_guard.py:202`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L202) | `def _parse_network(value)` |
| `build_offensive_commands` | function | [`core/scope_guard.py:147`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L147) | `def build_offensive_commands(command_categories)` |
| `evaluate` | method | [`core/scope_guard.py:347`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L347) | `def evaluate(self, command, target)` |
| `from_value` | method | [`core/scope_guard.py:105`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L105) | `def from_value(cls, value)` |
| `network_denied` | function | [`core/scope_guard.py:289`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L289) | `def network_denied(network, entries)` |
| `network_in_scope` | function | [`core/scope_guard.py:271`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L271) | `def network_in_scope(network, entries)` |
| `normalize_scope` | function | [`core/scope_guard.py:163`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L163) | `def normalize_scope(entries)` |
| `target_in_deny` | function | [`core/scope_guard.py:254`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L254) | `def target_in_deny(target, entries)` |
| `target_in_scope` | function | [`core/scope_guard.py:218`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/scope_guard.py#L218) | `def target_in_scope(target, entries)` |
| `is_secret_env_name` | function | [`core/secret_env.py:57`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secret_env.py#L57) | `def is_secret_env_name(name)` |
| `scrubbed_environment` | function | [`core/secret_env.py:94`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secret_env.py#L94) | `def scrubbed_environment(environment, keep)` |
| `secret_env_names_in` | function | [`core/secret_env.py:78`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secret_env.py#L78) | `def secret_env_names_in(environment)` |
| `_seal_key` | function | [`core/secrets.py:136`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py#L136) | `def _seal_key(sessions_dir)` |
| `build_sshpass_command` | function | [`core/secrets.py:53`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py#L53) | `def build_sshpass_command(password, ssh_args)` |
| `require_encryption_key` | function | [`core/secrets.py:25`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py#L25) | `def require_encryption_key(env_key, secret_file)` |
| `seal_secret` | function | [`core/secrets.py:150`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py#L150) | `def seal_secret(plaintext)` |
| `set_sshpass_env` | function | [`core/secrets.py:82`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py#L82) | `def set_sshpass_env(password)` |
| `store_secret_owner_only` | function | [`core/secrets.py:101`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py#L101) | `def store_secret_owner_only(path, text)` |
| `unseal_secret` | function | [`core/secrets.py:185`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py#L185) | `def unseal_secret(stored)` |
| `anti_debug` | function | [`core/security.py:18`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/security.py#L18) | `def anti_debug()` |
| `generate_certificates` | function | [`core/security.py:58`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/security.py#L58) | `def generate_certificates(output_dir)` |
| `_mirror` | function | [`core/session_secrets.py:161`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/session_secrets.py#L161) | `def _mirror(config_obj, aes_hex, rat_key, session_magic)` |
| `_rekey_sealed_credentials` | function | [`core/session_secrets.py:78`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/session_secrets.py#L78) | `def _rekey_sealed_credentials(payload, old_key, new_key)` |
| `_valid_session_token` | function | [`core/session_secrets.py:152`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/session_secrets.py#L152) | `def _valid_session_token(value, hex_len)` |
| `ensure_session_secrets` | function | [`core/session_secrets.py:118`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/session_secrets.py#L118) | `def ensure_session_secrets(config_obj, rotate, sessions_dir)` |
| `rotate_session_secrets` | function | [`core/session_secrets.py:38`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/session_secrets.py#L38) | `def rotate_session_secrets(config_obj, sessions_dir)` |
| `TerminalGuard` | class | [`core/terminal_guard.py:76`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/terminal_guard.py#L76) | `class TerminalGuard` |
| `__enter__` | method | [`core/terminal_guard.py:94`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/terminal_guard.py#L94) | `def __enter__(self)` |
| `__exit__` | method | [`core/terminal_guard.py:107`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/terminal_guard.py#L107) | `def __exit__(self)` |
| `__init__` | method | [`core/terminal_guard.py:88`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/terminal_guard.py#L88) | `def __init__(self)` |
| `_tty_fd` | function | [`core/terminal_guard.py:33`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/terminal_guard.py#L33) | `def _tty_fd()` |
| `apply_stty_sane` | function | [`core/terminal_guard.py:65`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/terminal_guard.py#L65) | `def apply_stty_sane()` |
| `emit_restore_sequences` | function | [`core/terminal_guard.py:44`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/terminal_guard.py#L44) | `def emit_restore_sequences()` |
| `restore` | method | [`core/terminal_guard.py:111`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/terminal_guard.py#L111) | `def restore(self)` |
| `_is_emoji_codepoint` | function | [`core/text.py:82`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text.py#L82) | `def _is_emoji_codepoint(code)` |
| `_mask` | function | [`core/text.py:132`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text.py#L132) | `def _mask(match)` |
| `contains_emoji` | function | [`core/text.py:90`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text.py#L90) | `def contains_emoji(text)` |
| `escape_html_content` | function | [`core/text.py:58`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text.py#L58) | `def escape_html_content(value)` |
| `escape_powershell_single_quoted` | function | [`core/text.py:70`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text.py#L70) | `def escape_powershell_single_quoted(value)` |
| `iter_emoji_spans` | function | [`core/text.py:105`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text.py#L105) | `def iter_emoji_spans(text)` |
| `redact_command_line` | function | [`core/text.py:164`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text.py#L164) | `def redact_command_line(text)` |
| `redact_secrets` | function | [`core/text.py:143`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text.py#L143) | `def redact_secrets(text)` |
| `redact_text` | function | [`core/text.py:121`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text.py#L121) | `def redact_text(text)` |
| `truncate_text` | function | [`core/text_utils.py:10`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/text_utils.py#L10) | `def truncate_text(value, max_len, marker)` |
| `tls_lab_fallback_context` | function | [`core/tls.py:73`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/tls.py#L73) | `def tls_lab_fallback_context()` |
| `tls_lab_unverified_allowed` | function | [`core/tls.py:46`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/tls.py#L46) | `def tls_lab_unverified_allowed(host)` |
| `tls_secure_context` | function | [`core/tls.py:24`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/tls.py#L24) | `def tls_secure_context(extra_ca)` |
| `validate_fetch_url` | function | [`core/urls.py:18`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/urls.py#L18) | `def validate_fetch_url(url)` |
| `check_lhost` | function | [`core/validators.py:40`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py#L40) | `def check_lhost(lhost)` |
| `check_lport` | function | [`core/validators.py:54`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py#L54) | `def check_lport(lport)` |
| `check_port` | function | [`core/validators.py:64`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py#L64) | `def check_port(port, name)` |
| `check_rhost` | function | [`core/validators.py:26`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py#L26) | `def check_rhost(rhost)` |
| `require_lhost` | function | [`core/validators.py:94`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py#L94) | `def require_lhost(params)` |
| `require_lport` | function | [`core/validators.py:107`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py#L107) | `def require_lport(params)` |
| `require_rhost` | function | [`core/validators.py:77`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py#L77) | `def require_rhost(params)` |
| `require_rport` | function | [`core/validators.py:120`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/validators.py#L120) | `def require_rport(params)` |
| `Config` | class | [`discord_c2.py:86`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/discord_c2.py#L86) | `class Config` |
| `SecureSessionManager` | class | [`discord_c2.py:27`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/discord_c2.py#L27) | `class SecureSessionManager` |
| `__getitem__` | method | [`discord_c2.py:92`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/discord_c2.py#L92) | `def __getitem__(self, key)` |
| `__init__` | method | [`discord_c2.py:28`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/discord_c2.py#L28) | `def __init__(self)` |
| `__init__` | method | [`discord_c2.py:87`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/discord_c2.py#L87) | `def __init__(self, config_dict)` |
| `add_cli` | function | [`discord_c2.py:206`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/discord_c2.py#L206) | `def add_cli(ctx, new_client_id)` |
| `addcli` | function | [`discord_c2.py:278`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/discord_c2.py#L278) | `def addcli(ctx, new_client_id)` |
| `c2` | function | [`discord_c2.py:283`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/discord_c2.py#L283) | `def c2(ctx)` |
| `check_lockout` | method | [`discord_c2.py:40`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/discord_c2.py#L40) | `def check_lockout(self, user_id)` |
| `check_rate_limit` | method | [`discord_c2.py:49`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/discord_c2.py#L49) | `def check_rate_limit(self, user_id)` |

Next: [SYMBOLS_p9.md](Agent-SYMBOLS_p9)
