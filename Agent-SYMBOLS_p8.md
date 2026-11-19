# Symbols (page 8 of 54)
Previous: [SYMBOLS_p7.md](Agent-SYMBOLS_p7)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `generate_secure_defaults` | function | [`core/credential_vault.py:215`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/credential_vault.py#L215) | `def generate_secure_defaults()` |
| `rotate_aes_key` | function | [`core/credential_vault.py:186`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/credential_vault.py#L186) | `def rotate_aes_key(payload, current_key)` |
| `seal_payload` | function | [`core/credential_vault.py:141`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/credential_vault.py#L141) | `def seal_payload(payload, key)` |
| `seal_value` | function | [`core/credential_vault.py:93`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/credential_vault.py#L93) | `def seal_value(plaintext, key)` |
| `unseal_payload` | function | [`core/credential_vault.py:164`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/credential_vault.py#L164) | `def unseal_payload(payload, key)` |
| `unseal_value` | function | [`core/credential_vault.py:112`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/credential_vault.py#L112) | `def unseal_value(sealed, key)` |
| `AESdecrypt` | function | [`core/crypto.py:122`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/crypto.py#L122) | `def AESdecrypt(data, key)` |
| `AESencrypt` | function | [`core/crypto.py:98`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/crypto.py#L98) | `def AESencrypt(plaintext, key)` |
| `derive_key` | function | [`core/crypto.py:36`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/crypto.py#L36) | `def derive_key(password, salt)` |
| `dropFile` | function | [`core/crypto.py:154`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/crypto.py#L154) | `def dropFile(key, ciphertext)` |
| `generate_salt` | function | [`core/crypto.py:24`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/crypto.py#L24) | `def generate_salt(length)` |
| `generate_xor_key` | function | [`core/crypto.py:83`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/crypto.py#L83) | `def generate_xor_key(length)` |
| `xor_encrypt_decrypt` | function | [`core/crypto.py:67`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/crypto.py#L67) | `def xor_encrypt_decrypt(data, key)` |
| `clear_cache` | function | [`core/defaults.py:44`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/defaults.py#L44) | `def clear_cache()` |
| `common_wordlists` | function | [`core/defaults.py:90`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/defaults.py#L90) | `def common_wordlists()` |
| `default_lport` | function | [`core/defaults.py:63`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/defaults.py#L63) | `def default_lport()` |
| `default_rport` | function | [`core/defaults.py:72`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/defaults.py#L72) | `def default_rport()` |
| `get` | function | [`core/defaults.py:49`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/defaults.py#L49) | `def get(section, key, default)` |
| `load_defaults` | function | [`core/defaults.py:21`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/defaults.py#L21) | `def load_defaults(path)` |
| `rockyou_wordlist` | function | [`core/defaults.py:81`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/defaults.py#L81) | `def rockyou_wordlist()` |
| `sessions_dir` | function | [`core/defaults.py:100`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/defaults.py#L100) | `def sessions_dir()` |
| `DependencyReport` | class | [`core/dependencies.py:268`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L268) | `class DependencyReport` |
| `DependencySpec` | class | [`core/dependencies.py:66`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L66) | `class DependencySpec` |
| `DependencyStatus` | class | [`core/dependencies.py:253`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L253) | `class DependencyStatus` |
| `MissingDependencyError` | class | [`core/dependencies.py:37`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L37) | `class MissingDependencyError(ImportError)` |
| `_DeferredImport` | class | [`core/dependencies.py:101`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L101) | `class _DeferredImport` |
| `__bool__` | method | [`core/dependencies.py:152`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L152) | `def __bool__(self)` |
| `__call__` | method | [`core/dependencies.py:136`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L136) | `def __call__(self)` |
| `__getattr__` | method | [`core/dependencies.py:132`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L132) | `def __getattr__(self, _name)` |
| `__getitem__` | method | [`core/dependencies.py:140`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L140) | `def __getitem__(self, _key)` |
| `__init__` | method | [`core/dependencies.py:45`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L45) | `def __init__(self, import_name, pip_package, feature)` |
| `__init__` | method | [`core/dependencies.py:115`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L115) | `def __init__(self, spec)` |
| `__iter__` | method | [`core/dependencies.py:144`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L144) | `def __iter__(self)` |
| `__len__` | method | [`core/dependencies.py:148`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L148) | `def __len__(self)` |
| `_raise` | method | [`core/dependencies.py:123`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L123) | `def _raise(self)` |
| `_spec_for` | function | [`core/dependencies.py:157`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L157) | `def _spec_for(import_name, pip_package, feature)` |
| `collect_dependency_report` | function | [`core/dependencies.py:312`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L312) | `def collect_dependency_report()` |
| `format_report` | function | [`core/dependencies.py:323`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L323) | `def format_report(report)` |
| `main` | function | [`core/dependencies.py:368`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L368) | `def main()` |
| `missing` | method | [`core/dependencies.py:278`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L278) | `def missing(self)` |
| `ok` | method | [`core/dependencies.py:283`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L283) | `def ok(self)` |
| `optional_attr` | function | [`core/dependencies.py:209`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L209) | `def optional_attr(import_name, attr)` |
| `optional_import` | function | [`core/dependencies.py:183`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L183) | `def optional_import(import_name)` |
| `probe_python_dependency` | function | [`core/dependencies.py:288`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/dependencies.py#L288) | `def probe_python_dependency(spec)` |
| `ErrorAdvice` | class | [`core/error_advice.py:27`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/error_advice.py#L27) | `class ErrorAdvice` |
| `ErrorAdviceConfig` | class | [`core/error_advice.py:16`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/error_advice.py#L16) | `class ErrorAdviceConfig` |
| `docs_url` | method | [`core/error_advice.py:35`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/error_advice.py#L35) | `def docs_url(self, config)` |
| `get_advice` | function | [`core/error_advice.py:74`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/error_advice.py#L74) | `def get_advice(key)` |
| `render_advice` | function | [`core/error_advice.py:86`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/error_advice.py#L86) | `def render_advice(key, config)` |
| `AuthError` | class | [`core/errors.py:92`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L92) | `class AuthError(LazyOwnError)` |
| `ConfigError` | class | [`core/errors.py:78`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L78) | `class ConfigError(LazyOwnError)` |
| `DatabaseError` | class | [`core/errors.py:113`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L113) | `class DatabaseError(LazyOwnError)` |
| `ErrorCode` | class | [`core/errors.py:10`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L10) | `class ErrorCode(IntEnum)` |
| `LazyOwnError` | class | [`core/errors.py:58`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L58) | `class LazyOwnError(Exception)` |
| `NetworkError` | class | [`core/errors.py:120`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L120) | `class NetworkError(LazyOwnError)` |
| `PayloadError` | class | [`core/errors.py:106`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L106) | `class PayloadError(LazyOwnError)` |
| `PermissionError` | class | [`core/errors.py:127`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L127) | `class PermissionError(LazyOwnError)` |
| `TargetError` | class | [`core/errors.py:85`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L85) | `class TargetError(LazyOwnError)` |
| `ToolError` | class | [`core/errors.py:99`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L99) | `class ToolError(LazyOwnError)` |
| `ValidationError` | class | [`core/errors.py:134`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L134) | `class ValidationError(LazyOwnError)` |
| `__init__` | method | [`core/errors.py:61`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L61) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:81`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L81) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:88`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L88) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:95`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L95) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:102`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L102) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:109`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L109) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:116`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L116) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:123`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L123) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:130`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L130) | `def __init__(self, message, error_code)` |
| `__init__` | method | [`core/errors.py:137`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L137) | `def __init__(self, message, error_code)` |
| `__str__` | method | [`core/errors.py:74`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L74) | `def __str__(self)` |
| `to_dict` | method | [`core/errors.py:66`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/errors.py#L66) | `def to_dict(self)` |
| `_validate_input` | function | [`core/executor.py:41`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/executor.py#L41) | `def _validate_input(command)` |
| `_validate_timeout` | function | [`core/executor.py:75`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/executor.py#L75) | `def _validate_timeout(timeout)` |
| `run_shell` | function | [`core/executor.py:149`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/executor.py#L149) | `def run_shell(cmd)` |
| `safe_run` | function | [`core/executor.py:96`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/executor.py#L96) | `def safe_run(command)` |
| `safe_run` | function | [`core/executor.py:98`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/executor.py#L98) | `def safe_run(command)` |
| `safe_run` | function | [`core/executor.py:101`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/executor.py#L101) | `def safe_run(command)` |
| `SecurityViolation` | class | [`core/hardening.py:133`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L133) | `class SecurityViolation(PermissionError)` |
| `_is_emoji_codepoint` | function | [`core/hardening.py:714`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L714) | `def _is_emoji_codepoint(code)` |
| `_mask` | function | [`core/hardening.py:853`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L853) | `def _mask(match)` |
| `_seal_key` | function | [`core/hardening.py:756`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L756) | `def _seal_key(sessions_dir)` |
| `build_sshpass_command` | function | [`core/hardening.py:250`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L250) | `def build_sshpass_command(password, ssh_args)` |
| `contains_emoji` | function | [`core/hardening.py:722`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L722) | `def contains_emoji(text)` |
| `defused_xml_parse` | function | [`core/hardening.py:412`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L412) | `def defused_xml_parse(source)` |
| `escape_html_content` | function | [`core/hardening.py:298`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L298) | `def escape_html_content(value)` |
| `escape_powershell_single_quoted` | function | [`core/hardening.py:112`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L112) | `def escape_powershell_single_quoted(value)` |
| `is_safe_dir_path` | function | [`core/hardening.py:578`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L578) | `def is_safe_dir_path(raw)` |
| `is_safe_path_segment` | function | [`core/hardening.py:557`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L557) | `def is_safe_path_segment(segment)` |
| `is_safe_yaml_name` | function | [`core/hardening.py:604`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L604) | `def is_safe_yaml_name(name)` |
| `iter_emoji_spans` | function | [`core/hardening.py:737`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L737) | `def iter_emoji_spans(text)` |
| `redact_text` | function | [`core/hardening.py:842`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L842) | `def redact_text(text)` |
| `reject_option_injection` | function | [`core/hardening.py:93`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L93) | `def reject_option_injection(argv)` |
| `require_encryption_key` | function | [`core/hardening.py:384`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L384) | `def require_encryption_key(env_key, secret_file)` |
| `safe_clipboard_copy` | function | [`core/hardening.py:211`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L211) | `def safe_clipboard_copy(content)` |
| `safe_join_under` | function | [`core/hardening.py:623`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L623) | `def safe_join_under(base_dir, user_path)` |
| `safe_open_under` | function | [`core/hardening.py:652`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L652) | `def safe_open_under(base_dir, user_path, mode)` |
| `safe_path_join` | function | [`core/hardening.py:310`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L310) | `def safe_path_join(base_dir, user_path)` |
| `safe_subprocess_run` | function | [`core/hardening.py:158`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L158) | `def safe_subprocess_run(argv)` |
| `sanitize_filename` | function | [`core/hardening.py:434`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L434) | `def sanitize_filename(filename, max_length)` |
| `seal_secret` | function | [`core/hardening.py:770`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L770) | `def seal_secret(plaintext)` |
| `set_sshpass_env` | function | [`core/hardening.py:279`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L279) | `def set_sshpass_env(password)` |
| `store_secret_owner_only` | function | [`core/hardening.py:679`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L679) | `def store_secret_owner_only(path, text)` |
| `terminal_env` | function | [`core/hardening.py:137`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L137) | `def terminal_env(base)` |
| `tls_lab_fallback_context` | function | [`core/hardening.py:506`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L506) | `def tls_lab_fallback_context()` |
| `tls_lab_unverified_allowed` | function | [`core/hardening.py:479`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L479) | `def tls_lab_unverified_allowed(host)` |
| `tls_secure_context` | function | [`core/hardening.py:454`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L454) | `def tls_secure_context(extra_ca)` |
| `unseal_secret` | function | [`core/hardening.py:801`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L801) | `def unseal_secret(stored)` |
| `validate_host` | function | [`core/hardening.py:364`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L364) | `def validate_host(host)` |
| `validate_network_cidr` | function | [`core/hardening.py:336`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L336) | `def validate_network_cidr(cidr)` |
| `validate_port_spec` | function | [`core/hardening.py:348`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L348) | `def validate_port_spec(ports)` |
| `validate_upstream_path` | function | [`core/hardening.py:528`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/hardening.py#L528) | `def validate_upstream_path(path)` |
| `is_engagement_target` | function | [`core/host_policy.py:95`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/host_policy.py#L95) | `def is_engagement_target(value)` |
| `is_file_like` | function | [`core/host_policy.py:77`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/host_policy.py#L77) | `def is_file_like(value)` |
| `is_valid_cidr` | function | [`core/host_policy.py:36`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/host_policy.py#L36) | `def is_valid_cidr(value)` |
| `is_valid_host` | function | [`core/host_policy.py:52`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/host_policy.py#L52) | `def is_valid_host(value)` |
| `rejects_shell_meta` | function | [`core/host_policy.py:24`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/host_policy.py#L24) | `def rejects_shell_meta(value)` |
| `display_news` | function | [`core/http.py:198`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/http.py#L198) | `def display_news(titles, links, scores)` |
| `exploitalert` | function | [`core/http.py:106`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/http.py#L106) | `def exploitalert(content)` |
| `generate_http_req` | function | [`core/http.py:18`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/http.py#L18) | `def generate_http_req(host, port, uri, custom_header, cmd)` |
| `get_banner` | function | [`core/http.py:50`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/http.py#L50) | `def get_banner(host, port)` |
| `get_command` | function | [`core/http.py:69`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/http.py#L69) | `def get_command(url, lhost)` |
| `inject_payloads` | function | [`core/http.py:211`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/http.py#L211) | `def inject_payloads(urls, payload_url, request_timeout)` |
| `nvddb` | function | [`core/http.py:143`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/http.py#L143) | `def nvddb(content)` |
| `packetstormsecurity` | function | [`core/http.py:125`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/http.py#L125) | `def packetstormsecurity(content)` |
| `scrape_news` | function | [`core/http.py:174`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/http.py#L174) | `def scrape_news()` |
| `send_command` | function | [`core/http.py:87`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/http.py#L87) | `def send_command(cmd, url, lhost)` |
| `BudgetConfig` | class | [`core/llm_budget.py:103`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L103) | `class BudgetConfig` |
| `BudgetExceeded` | class | [`core/llm_budget.py:54`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L54) | `class BudgetExceeded(RuntimeError)` |
| `BudgetGuard` | class | [`core/llm_budget.py:310`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L310) | `class BudgetGuard` |
| `BudgetLedger` | class | [`core/llm_budget.py:176`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L176) | `class BudgetLedger` |
| `BudgetedBackend` | class | [`core/llm_budget.py:408`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L408) | `class BudgetedBackend` |
| `LLMBackendLike` | class | [`core/llm_budget.py:58`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L58) | `class LLMBackendLike(Protocol)` |
| `LedgerEntry` | class | [`core/llm_budget.py:132`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L132) | `class LedgerEntry` |
| `ModelPrice` | class | [`core/llm_budget.py:69`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L69) | `class ModelPrice` |
| `TokenEstimator` | class | [`core/llm_budget.py:268`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L268) | `class TokenEstimator` |
| `__init__` | method | [`core/llm_budget.py:278`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L278) | `def __init__(self, encoding_name)` |
| `__init__` | method | [`core/llm_budget.py:319`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L319) | `def __init__(self, config, estimator, ledger)` |
| `__init__` | method | [`core/llm_budget.py:417`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L417) | `def __init__(self, inner, guard, model)` |
| `_coerce_bool` | function | [`core/llm_budget.py:476`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L476) | `def _coerce_bool(value, default)` |
| `_coerce_positive_float` | function | [`core/llm_budget.py:520`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L520) | `def _coerce_positive_float(value, default)` |
| `_coerce_positive_int` | function | [`core/llm_budget.py:536`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L536) | `def _coerce_positive_int(value, default)` |
| `_coerce_price_table` | function | [`core/llm_budget.py:496`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L496) | `def _coerce_price_table(value)` |
| `_empty_state` | method | [`core/llm_budget.py:189`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L189) | `def _empty_state(self)` |
| `_has_required_methods` | function | [`core/llm_budget.py:642`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L642) | `def _has_required_methods(backend)` |
| `_load` | method | [`core/llm_budget.py:193`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L193) | `def _load(self)` |
| `_load_encoding` | method | [`core/llm_budget.py:283`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L283) | `def _load_encoding(encoding_name)` |
| `_now_iso` | function | [`core/llm_budget.py:163`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L163) | `def _now_iso(now)` |
| `_save` | method | [`core/llm_budget.py:215`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L215) | `def _save(self, state)` |
| `_state` | method | [`core/llm_budget.py:226`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L226) | `def _state(self)` |
| `_today_utc` | function | [`core/llm_budget.py:150`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L150) | `def _today_utc(now)` |
| `calls_today` | method | [`core/llm_budget.py:256`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L256) | `def calls_today(self)` |
| `complete` | method | [`core/llm_budget.py:65`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L65) | `def complete(self, system, user, max_tokens, temperature)` |
| `complete` | method | [`core/llm_budget.py:435`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L435) | `def complete(self, system, user, max_tokens, temperature)` |
| `count` | method | [`core/llm_budget.py:292`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L292) | `def count(self, text)` |
| `default_model_prices` | function | [`core/llm_budget.py:442`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L442) | `def default_model_prices()` |
| `default_sessions_dir` | function | [`core/llm_budget.py:461`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L461) | `def default_sessions_dir()` |
| `estimate_and_check` | method | [`core/llm_budget.py:356`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L356) | `def estimate_and_check(self, prompt, model, output_tokens)` |
| `estimate_cost` | method | [`core/llm_budget.py:343`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L343) | `def estimate_cost(self, model, input_tokens, output_tokens)` |
| `format_budget_status` | function | [`core/llm_budget.py:616`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L616) | `def format_budget_status(config, ledger)` |
| `from_mapping` | method | [`core/llm_budget.py:81`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L81) | `def from_mapping(cls, data)` |
| `generate` | method | [`core/llm_budget.py:61`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L61) | `def generate(self, prompt)` |
| `generate` | method | [`core/llm_budget.py:422`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L422) | `def generate(self, prompt)` |
| `load_budget_config` | function | [`core/llm_budget.py:552`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L552) | `def load_budget_config(payload, sessions_dir)` |
| `price_for` | method | [`core/llm_budget.py:329`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L329) | `def price_for(self, model)` |
| `read_budget_status` | function | [`core/llm_budget.py:585`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L585) | `def read_budget_status(payload, sessions_dir)` |
| `record` | method | [`core/llm_budget.py:232`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L232) | `def record(self, entry)` |
| `reset` | method | [`core/llm_budget.py:261`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L261) | `def reset(self)` |
| `spent_today` | method | [`core/llm_budget.py:251`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L251) | `def spent_today(self)` |
| `stream_generate` | method | [`core/llm_budget.py:63`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L63) | `def stream_generate(self, prompt)` |
| `stream_generate` | method | [`core/llm_budget.py:430`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L430) | `def stream_generate(self, prompt)` |
| `wrap_backend_with_budget` | function | [`core/llm_budget.py:657`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_budget.py#L657) | `def wrap_backend_with_budget(backend, config, estimator, model, ledger)` |
| `KeyPool` | class | [`core/llm_key_pool.py:67`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L67) | `class KeyPool` |
| `__init__` | method | [`core/llm_key_pool.py:76`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L76) | `def __init__(self, cooldown_sec)` |
| `_dedupe` | function | [`core/llm_key_pool.py:55`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L55) | `def _dedupe(keys)` |
| `_is_real_key` | function | [`core/llm_key_pool.py:39`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L39) | `def _is_real_key(value)` |
| `_pool_entries` | function | [`core/llm_key_pool.py:179`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L179) | `def _pool_entries(raw)` |
| `available` | method | [`core/llm_key_pool.py:163`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L163) | `def available(self, backend, now)` |
| `build_from_config` | function | [`core/llm_key_pool.py:208`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L208) | `def build_from_config(config, pool)` |
| `get_key_pool` | function | [`core/llm_key_pool.py:238`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L238) | `def get_key_pool()` |
| `has_pool` | method | [`core/llm_key_pool.py:107`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L107) | `def has_pool(self, backend)` |
| `mark_exhausted` | method | [`core/llm_key_pool.py:149`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L149) | `def mark_exhausted(self, backend, key, now)` |
| `next_key` | method | [`core/llm_key_pool.py:117`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L117) | `def next_key(self, backend, now)` |
| `note_quota_error` | function | [`core/llm_key_pool.py:274`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L274) | `def note_quota_error(backend, key)` |
| `refresh_from_config` | function | [`core/llm_key_pool.py:243`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L243) | `def refresh_from_config(config)` |
| `reset` | method | [`core/llm_key_pool.py:171`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L171) | `def reset(self)` |
| `resolve_pooled_key` | function | [`core/llm_key_pool.py:249`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L249) | `def resolve_pooled_key(backend, config, fallback)` |
| `set_keys` | method | [`core/llm_key_pool.py:88`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L88) | `def set_keys(self, backend, keys)` |
| `size` | method | [`core/llm_key_pool.py:112`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/llm_key_pool.py#L112) | `def size(self, backend)` |
| `StructuredLogConfig` | class | [`core/logging.py:42`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/logging.py#L42) | `class StructuredLogConfig` |
| `StructuredLogger` | class | [`core/logging.py:139`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/logging.py#L139) | `class StructuredLogger(Logger)` |
| `_ConsoleFormatter` | class | [`core/logging.py:121`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/logging.py#L121) | `class _ConsoleFormatter(Formatter)` |
| `_JsonLineFormatter` | class | [`core/logging.py:71`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/logging.py#L71) | `class _JsonLineFormatter(Formatter)` |
| `__init__` | method | [`core/logging.py:74`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/logging.py#L74) | `def __init__(self, redacted_fields)` |
| `_log_factory` | function | [`core/logging.py:180`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/logging.py#L180) | `def _log_factory(name, config)` |
| `format` | method | [`core/logging.py:78`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/logging.py#L78) | `def format(self, record)` |
| `format` | method | [`core/logging.py:132`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/logging.py#L132) | `def format(self, record)` |
| `get_logger` | function | [`core/logging.py:231`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/logging.py#L231) | `def get_logger(name)` |
| `install_json_handler` | function | [`core/logging.py:251`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/logging.py#L251) | `def install_json_handler(name, config)` |
| `makeRecord` | method | [`core/logging.py:148`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/logging.py#L148) | `def makeRecord(self, name, level, fn, lno, msg, args, exc_info, func, extra, sinfo)` |
| `reconfigure` | function | [`core/logging.py:300`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/logging.py#L300) | `def reconfigure(config)` |
| `create_arp_packet` | function | [`core/network.py:33`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/network.py#L33) | `def create_arp_packet(src_mac, src_ip, dst_ip, dst_mac)` |
| `get_banner` | function | [`core/network.py:134`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/network.py#L134) | `def get_banner(ip, port)` |
| `get_network_info` | function | [`core/network.py:154`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/network.py#L154) | `def get_network_info()` |
| `get_open_ports` | function | [`core/network.py:105`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/network.py#L105) | `def get_open_ports()` |
| `is_port_in_use` | function | [`core/network.py:120`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/network.py#L120) | `def is_port_in_use(port, host)` |
| `parse_ip_mac` | function | [`core/network.py:18`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/network.py#L18) | `def parse_ip_mac(input_string)` |
| `parse_proc_net_file` | function | [`core/network.py:78`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/network.py#L78) | `def parse_proc_net_file(file_path)` |
| `send_packet` | function | [`core/network.py:66`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/network.py#L66) | `def send_packet(packet, iface)` |
| `OperatorParam` | class | [`core/param_registry.py:116`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L116) | `class OperatorParam` |
| `_entry_to_param` | function | [`core/param_registry.py:206`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L206) | `def _entry_to_param(name, entry)` |
| `_write` | function | [`core/param_registry.py:484`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L484) | `def _write(entries, root)` |
| `apply_to_schema` | function | [`core/param_registry.py:439`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L439) | `def apply_to_schema(root)` |
| `as_entry` | method | [`core/param_registry.py:135`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L135) | `def as_entry(self)` |
| `create_param` | function | [`core/param_registry.py:293`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L293) | `def create_param(name, kind, default, description, category, root)` |
| `delete_param` | function | [`core/param_registry.py:389`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L389) | `def delete_param(name, root)` |
| `effective_value` | function | [`core/param_registry.py:189`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L189) | `def effective_value(entry)` |
| `list_params` | function | [`core/param_registry.py:258`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L258) | `def list_params(root, include_builtin, keyword)` |
| `load_entries` | function | [`core/param_registry.py:228`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L228) | `def load_entries(root)` |
| `normalise_kind` | function | [`core/param_registry.py:174`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L174) | `def normalise_kind(kind)` |
| `operator_specs` | function | [`core/param_registry.py:427`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L427) | `def operator_specs(root)` |
| `param_value` | function | [`core/param_registry.py:413`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L413) | `def param_value(name, root)` |
| `registry_path` | function | [`core/param_registry.py:160`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L160) | `def registry_path(root)` |
| `sync_shell_params` | function | [`core/param_registry.py:461`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L461) | `def sync_shell_params(shell, root)` |
| `to_spec` | method | [`core/param_registry.py:144`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L144) | `def to_spec(self)` |
| `update_param` | function | [`core/param_registry.py:343`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/param_registry.py#L343) | `def update_param(name, default, description, kind, category, root)` |
| `strip_ansi` | function | [`core/parsers.py:15`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/parsers.py#L15) | `def strip_ansi(text)` |
| `FieldKind` | class | [`core/payload_schema.py:79`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L79) | `class FieldKind(StrEnum)` |
| `FieldSpec` | class | [`core/payload_schema.py:107`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L107) | `class FieldSpec` |
| `Severity` | class | [`core/payload_schema.py:98`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L98) | `class Severity(StrEnum)` |
| `ValidationIssue` | class | [`core/payload_schema.py:149`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L149) | `class ValidationIssue` |
| `_coerce_bool` | function | [`core/payload_schema.py:385`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L385) | `def _coerce_bool(raw)` |
| `_coerce_int` | function | [`core/payload_schema.py:370`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L370) | `def _coerce_int(raw)` |
| `_coerce_list` | function | [`core/payload_schema.py:312`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L312) | `def _coerce_list(raw)` |
| `_load_operator_specs` | function | [`core/payload_schema.py:2578`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L2578) | `def _load_operator_specs()` |
| `_spec` | function | [`core/payload_schema.py:405`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L405) | `def _spec(name, kind, default, description)` |
| `_validate_bool` | function | [`core/payload_schema.py:202`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L202) | `def _validate_bool(value)` |
| `_validate_c2_tls_verify` | function | [`core/payload_schema.py:330`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L330) | `def _validate_c2_tls_verify(value)` |
| `_validate_hex` | function | [`core/payload_schema.py:261`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L261) | `def _validate_hex(value)` |
| `_validate_hostname` | function | [`core/payload_schema.py:227`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L227) | `def _validate_hostname(value)` |
| `_validate_int` | function | [`core/payload_schema.py:178`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L178) | `def _validate_int(value)` |
| `_validate_interface` | function | [`core/payload_schema.py:253`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L253) | `def _validate_interface(value)` |
| `_validate_ip` | function | [`core/payload_schema.py:219`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L219) | `def _validate_ip(value)` |
| `_validate_json_blob` | function | [`core/payload_schema.py:275`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L275) | `def _validate_json_blob(value)` |
| `_validate_list` | function | [`core/payload_schema.py:287`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L287) | `def _validate_list(value)` |
| `_validate_opaque` | function | [`core/payload_schema.py:326`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L326) | `def _validate_opaque(_value)` |
| `_validate_os_id` | function | [`core/payload_schema.py:269`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L269) | `def _validate_os_id(value)` |
| `_validate_path` | function | [`core/payload_schema.py:247`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L247) | `def _validate_path(value)` |
| `_validate_port` | function | [`core/payload_schema.py:192`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L192) | `def _validate_port(value)` |
| `_validate_string` | function | [`core/payload_schema.py:172`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L172) | `def _validate_string(value)` |
| `_validate_url` | function | [`core/payload_schema.py:239`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L239) | `def _validate_url(value)` |
| `categories` | function | [`core/payload_schema.py:2566`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L2566) | `def categories()` |
| `coerce_value` | function | [`core/payload_schema.py:2408`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L2408) | `def coerce_value(key, raw)` |
| `default_payload` | function | [`core/payload_schema.py:2558`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L2558) | `def default_payload()` |
| `field_for` | function | [`core/payload_schema.py:2403`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L2403) | `def field_for(key)` |
| `format_issue` | function | [`core/payload_schema.py:2540`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L2540) | `def format_issue(issue)` |
| `register_specs` | function | [`core/payload_schema.py:2362`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L2362) | `def register_specs(specs)` |
| `unregister_specs` | function | [`core/payload_schema.py:2385`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L2385) | `def unregister_specs(keys)` |
| `validate_payload` | function | [`core/payload_schema.py:2505`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L2505) | `def validate_payload(payload)` |
| `validate_value` | function | [`core/payload_schema.py:2431`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/payload_schema.py#L2431) | `def validate_value(key, value)` |
| `_drain_stderr` | function | [`core/process.py:221`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/process.py#L221) | `def _drain_stderr()` |
| `_print_run_command_status` | function | [`core/process.py:159`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/process.py#L159) | `def _print_run_command_status(command, elapsed, exit_code)` |
| `activate_server` | function | [`core/process.py:272`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/process.py#L272) | `def activate_server(httpd, url, lhost)` |
| `check_go_tool_installed` | function | [`core/process.py:34`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/process.py#L34) | `def check_go_tool_installed(tool_name)` |
| `check_sudo` | function | [`core/process.py:97`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/process.py#L97) | `def check_sudo()` |
| `ensure_tmux_session` | function | [`core/process.py:254`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/process.py#L254) | `def ensure_tmux_session(session_name)` |
| `handle_multiple_rhosts` | function | [`core/process.py:68`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/process.py#L68) | `def handle_multiple_rhosts(func)` |
| `is_binary_present` | function | [`core/process.py:54`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/process.py#L54) | `def is_binary_present(binary_name)` |
| `is_package_installed` | function | [`core/process.py:143`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/process.py#L143) | `def is_package_installed(package_name)` |
| `run` | function | [`core/process.py:108`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/process.py#L108) | `def run(command)` |
| `run_command` | function | [`core/process.py:183`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/process.py#L183) | `def run_command(command, timeout)` |
| `wrapper` | function | [`core/process.py:82`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/process.py#L82) | `def wrapper(self)` |
| `active_profile` | function | [`core/profiles.py:40`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/profiles.py#L40) | `def active_profile()` |
| `is_light` | function | [`core/profiles.py:59`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/profiles.py#L59) | `def is_light()` |
| `specs_for_profile` | function | [`core/profiles.py:64`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/profiles.py#L64) | `def specs_for_profile(specs)` |
| `_load_prompt_payload` | function | [`core/prompt.py:17`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/prompt.py#L17) | `def _load_prompt_payload()` |
| `copy2clip` | function | [`core/prompt.py:109`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/prompt.py#L109) | `def copy2clip(text)` |
| `get_git_info` | function | [`core/prompt.py:35`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/prompt.py#L35) | `def get_git_info()` |
| `get_kernel` | function | [`core/prompt.py:68`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/prompt.py#L68) | `def get_kernel()` |
| `get_local_ips` | function | [`core/prompt.py:87`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/prompt.py#L87) | `def get_local_ips()` |
| `get_terminal_size` | function | [`core/prompt.py:78`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/prompt.py#L78) | `def get_terminal_size()` |
| `get_venv_info` | function | [`core/prompt.py:60`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/prompt.py#L60) | `def get_venv_info()` |
| `getprompt` | function | [`core/prompt.py:127`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/prompt.py#L127) | `def getprompt()` |
| `BridgeCatalog` | class | [`core/protocols.py:62`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/protocols.py#L62) | `class BridgeCatalog(Protocol)` |
| `LLMBackend` | class | [`core/protocols.py:37`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/protocols.py#L37) | `class LLMBackend(Protocol)` |
| `MemoryStore` | class | [`core/protocols.py:51`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/protocols.py#L51) | `class MemoryStore(Protocol)` |
| `OutcomeEvaluator` | class | [`core/protocols.py:70`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/protocols.py#L70) | `class OutcomeEvaluator(Protocol)` |
| `Selector` | class | [`core/protocols.py:17`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/protocols.py#L17) | `class Selector(Protocol)` |
| `complete` | method | [`core/protocols.py:40`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/protocols.py#L40) | `def complete(self, system, user, max_tokens, temperature)` |
| `evaluate` | method | [`core/protocols.py:73`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/protocols.py#L73) | `def evaluate(self, command, output, target, phase)` |
| `filter` | method | [`core/protocols.py:65`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/protocols.py#L65) | `def filter(self, phase, os_id)` |
| `get` | method | [`core/protocols.py:56`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/protocols.py#L56) | `def get(self, key, default)` |
| `put` | method | [`core/protocols.py:54`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/protocols.py#L54) | `def put(self, key, value)` |
| `search` | method | [`core/protocols.py:58`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/protocols.py#L58) | `def search(self, query, k)` |
| `suggest` | method | [`core/protocols.py:27`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/protocols.py#L27) | `def suggest(self, target, phase, context)` |
| `generate_reverse_shell_password` | function | [`core/reverse_shell_secret.py:65`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/reverse_shell_secret.py#L65) | `def generate_reverse_shell_password()` |
| `is_configured_password_valid` | function | [`core/reverse_shell_secret.py:74`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/reverse_shell_secret.py#L74) | `def is_configured_password_valid(candidate, minimum_length)` |
| `load_reverse_shell_password` | function | [`core/reverse_shell_secret.py:41`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/reverse_shell_secret.py#L41) | `def load_reverse_shell_password(secret_path)` |
| `seal_reverse_shell_password` | function | [`core/reverse_shell_secret.py:24`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/reverse_shell_secret.py#L24) | `def seal_reverse_shell_password(plaintext)` |
| `get_console` | function | [`core/safe_console.py:42`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_console.py#L42) | `def get_console()` |
| `milestone_glyph` | function | [`core/safe_console.py:57`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_console.py#L57) | `def milestone_glyph(state)` |
| `panel_box` | function | [`core/safe_console.py:52`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_console.py#L52) | `def panel_box()` |
| `progress_bar` | function | [`core/safe_console.py:67`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_console.py#L67) | `def progress_bar(ratio, width)` |
| `supports_unicode` | function | [`core/safe_console.py:33`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_console.py#L33) | `def supports_unicode()` |
| `CommandInjectionError` | class | [`core/safe_exec.py:49`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L49) | `class CommandInjectionError(PermissionError)` |
| `UrlValidationError` | class | [`core/safe_exec.py:53`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L53) | `class UrlValidationError(PermissionError)` |
| `_communicate_group_managed` | function | [`core/safe_exec.py:141`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L141) | `def _communicate_group_managed(process, timeout, input_data)` |
| `_kill_process_tree` | function | [`core/safe_exec.py:111`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L111) | `def _kill_process_tree(process)` |
| `needs_shell` | function | [`core/safe_exec.py:57`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L57) | `def needs_shell(command)` |
| `safe_clear_screen` | function | [`core/safe_exec.py:287`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L287) | `def safe_clear_screen()` |
| `safe_file_read` | function | [`core/safe_exec.py:416`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L416) | `def safe_file_read(path)` |
| `safe_find_tool` | function | [`core/safe_exec.py:400`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L400) | `def safe_find_tool(name)` |
| `safe_git_clone` | function | [`core/safe_exec.py:329`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L329) | `def safe_git_clone(repo_url, target_dir)` |
| `safe_ip_show` | function | [`core/safe_exec.py:363`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L363) | `def safe_ip_show(interface)` |
| `safe_run_argv` | function | [`core/safe_exec.py:176`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L176) | `def safe_run_argv(argv)` |
| `safe_run_shell` | function | [`core/safe_exec.py:230`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L230) | `def safe_run_shell(command)` |
| `safe_system` | function | [`core/safe_exec.py:74`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L74) | `def safe_system(command)` |
| `validate_url` | function | [`core/safe_exec.py:302`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_exec.py#L302) | `def validate_url(url)` |
| `filter_columns` | function | [`core/safe_import.py:32`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_import.py#L32) | `def filter_columns(src_columns, dest_columns)` |
| `is_safe_identifier` | function | [`core/safe_import.py:20`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_import.py#L20) | `def is_safe_identifier(name)` |
| `safe_copy_tree` | function | [`core/safe_import.py:93`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_import.py#L93) | `def safe_copy_tree(src, dest)` |
| `safe_extract_zip` | function | [`core/safe_import.py:51`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_import.py#L51) | `def safe_extract_zip(archive, dest)` |
| `SafeRunResult` | class | [`core/safe_subprocess.py:44`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_subprocess.py#L44) | `class SafeRunResult` |
| `SafeRunner` | class | [`core/safe_subprocess.py:60`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_subprocess.py#L60) | `class SafeRunner` |
| `ShellNotAllowedError` | class | [`core/safe_subprocess.py:39`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_subprocess.py#L39) | `class ShellNotAllowedError(PermissionError)` |
| `__init__` | method | [`core/safe_subprocess.py:70`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_subprocess.py#L70) | `def __init__(self, audit_log_path)` |
| `_audit` | method | [`core/safe_subprocess.py:176`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_subprocess.py#L176) | `def _audit(self, record)` |
| `run` | method | [`core/safe_subprocess.py:73`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_subprocess.py#L73) | `def run(self, argv)` |
| `run_shell` | method | [`core/safe_subprocess.py:105`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/safe_subprocess.py#L105) | `def run_shell(self, command)` |
| `TaskScheduler` | class | [`core/scheduler.py:50`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L50) | `class TaskScheduler` |
| `_TaskInfo` | class | [`core/scheduler.py:41`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L41) | `class _TaskInfo` |
| `__init__` | method | [`core/scheduler.py:61`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L61) | `def __init__(self)` |
| `_cancel_internal` | method | [`core/scheduler.py:224`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L224) | `def _cancel_internal(self, name)` |
| `_run_once_wrapper` | method | [`core/scheduler.py:254`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L254) | `def _run_once_wrapper(self, name, func)` |
| `_run_stdlib_loop` | method | [`core/scheduler.py:268`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L268) | `def _run_stdlib_loop(self)` |
| `_schedule_recurring_stdlib` | method | [`core/scheduler.py:238`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L238) | `def _schedule_recurring_stdlib(self, info)` |
| `_wrapper` | function | [`core/scheduler.py:241`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L241) | `def _wrapper()` |
| `_wrapper` | function | [`core/scheduler.py:257`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L257) | `def _wrapper()` |
| `cancel_task` | method | [`core/scheduler.py:192`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L192) | `def cancel_task(self, name)` |
| `get_scheduler` | function | [`core/scheduler.py:285`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L285) | `def get_scheduler()` |
| `instance` | method | [`core/scheduler.py:73`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L73) | `def instance(cls)` |
| `list_tasks` | method | [`core/scheduler.py:205`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L205) | `def list_tasks(self)` |
| `schedule_once` | method | [`core/scheduler.py:157`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L157) | `def schedule_once(self, name, delay_seconds, func)` |
| `schedule_task` | method | [`core/scheduler.py:123`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L123) | `def schedule_task(self, name, interval_seconds, func)` |
| `start` | method | [`core/scheduler.py:81`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L81) | `def start(self)` |
| `stop` | method | [`core/scheduler.py:100`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/scheduler.py#L100) | `def stop(self)` |
| `anti_debug` | function | [`core/security.py:18`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/security.py#L18) | `def anti_debug()` |
| `generate_certificates` | function | [`core/security.py:58`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/security.py#L58) | `def generate_certificates(output_dir)` |
| `_mirror` | function | [`core/session_secrets.py:115`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/session_secrets.py#L115) | `def _mirror(config_obj, aes_hex, rat_key, session_magic)` |
| `_valid_session_token` | function | [`core/session_secrets.py:106`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/session_secrets.py#L106) | `def _valid_session_token(value, hex_len)` |
| `ensure_session_secrets` | function | [`core/session_secrets.py:72`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/session_secrets.py#L72) | `def ensure_session_secrets(config_obj, rotate, sessions_dir)` |
| `rotate_session_secrets` | function | [`core/session_secrets.py:38`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/session_secrets.py#L38) | `def rotate_session_secrets(config_obj, sessions_dir)` |
| `TerminalGuard` | class | [`core/terminal_guard.py:73`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/terminal_guard.py#L73) | `class TerminalGuard` |
| `__enter__` | method | [`core/terminal_guard.py:91`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/terminal_guard.py#L91) | `def __enter__(self)` |
| `__exit__` | method | [`core/terminal_guard.py:104`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/terminal_guard.py#L104) | `def __exit__(self)` |
| `__init__` | method | [`core/terminal_guard.py:85`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/terminal_guard.py#L85) | `def __init__(self)` |
| `_tty_fd` | function | [`core/terminal_guard.py:30`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/terminal_guard.py#L30) | `def _tty_fd()` |
| `apply_stty_sane` | function | [`core/terminal_guard.py:62`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/terminal_guard.py#L62) | `def apply_stty_sane()` |
| `emit_restore_sequences` | function | [`core/terminal_guard.py:41`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/terminal_guard.py#L41) | `def emit_restore_sequences()` |
| `restore` | method | [`core/terminal_guard.py:108`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/terminal_guard.py#L108) | `def restore(self)` |
| `truncate_text` | function | [`core/text_utils.py:10`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/text_utils.py#L10) | `def truncate_text(value, max_len, marker)` |
| `check_lhost` | function | [`core/validators.py:40`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/validators.py#L40) | `def check_lhost(lhost)` |
| `check_lport` | function | [`core/validators.py:54`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/validators.py#L54) | `def check_lport(lport)` |
| `check_port` | function | [`core/validators.py:64`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/validators.py#L64) | `def check_port(port, name)` |
| `check_rhost` | function | [`core/validators.py:26`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/validators.py#L26) | `def check_rhost(rhost)` |
| `require_lhost` | function | [`core/validators.py:94`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/validators.py#L94) | `def require_lhost(params)` |
| `require_lport` | function | [`core/validators.py:107`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/validators.py#L107) | `def require_lport(params)` |
| `require_rhost` | function | [`core/validators.py:77`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/validators.py#L77) | `def require_rhost(params)` |
| `require_rport` | function | [`core/validators.py:120`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/core/validators.py#L120) | `def require_rport(params)` |
| `_probe` | function | [`deploy/range/ad-mini/traffic-gen.py:21`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/deploy/range/ad-mini/traffic-gen.py#L21) | `def _probe(host, port)` |
| `main` | function | [`deploy/range/ad-mini/traffic-gen.py:35`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/deploy/range/ad-mini/traffic-gen.py#L35) | `def main()` |
| `Config` | class | [`discord_c2.py:86`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L86) | `class Config` |
| `SecureSessionManager` | class | [`discord_c2.py:27`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L27) | `class SecureSessionManager` |
| `__getitem__` | method | [`discord_c2.py:92`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L92) | `def __getitem__(self, key)` |
| `__init__` | method | [`discord_c2.py:28`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L28) | `def __init__(self)` |
| `__init__` | method | [`discord_c2.py:87`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L87) | `def __init__(self, config_dict)` |
| `add_cli` | function | [`discord_c2.py:206`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L206) | `def add_cli(ctx, new_client_id)` |
| `addcli` | function | [`discord_c2.py:278`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L278) | `def addcli(ctx, new_client_id)` |
| `c2` | function | [`discord_c2.py:283`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L283) | `def c2(ctx)` |
| `check_lockout` | method | [`discord_c2.py:40`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L40) | `def check_lockout(self, user_id)` |
| `check_rate_limit` | method | [`discord_c2.py:49`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L49) | `def check_rate_limit(self, user_id)` |
| `clients` | function | [`discord_c2.py:273`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L273) | `def clients(ctx)` |
| `create_session` | method | [`discord_c2.py:62`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L62) | `def create_session(self, user_id, client_id)` |
| `download_c2` | function | [`discord_c2.py:245`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L245) | `def download_c2(ctx, client_id, file_name)` |
| `exce_cmd` | function | [`discord_c2.py:130`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L130) | `def exce_cmd(ctx)` |
| `handle_file` | function | [`discord_c2.py:216`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L216) | `def handle_file(ctx)` |
| `load_payload` | function | [`discord_c2.py:96`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L96) | `def load_payload()` |
| `on_ready` | function | [`discord_c2.py:103`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L103) | `def on_ready()` |
| `register_failed_attempt` | method | [`discord_c2.py:33`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L33) | `def register_failed_attempt(self, user_id)` |
| `send_connected_clients` | function | [`discord_c2.py:256`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L256) | `def send_connected_clients(ctx)` |
| `start` | function | [`discord_c2.py:108`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L108) | `def start(ctx)` |
| `validate_session` | method | [`discord_c2.py:70`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/discord_c2.py#L70) | `def validate_session(self, user_id)` |
| `ctrl_c` | function | [`external/install_external.sh:13`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/external/install_external.sh#L13) | `` |
| `download` | function | [`external/install_external.sh:18`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/external/install_external.sh#L18) | `` |
| `_jq` | function | [`fast_run_as_r00t.sh:39`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L39) | `` |
| `check_deps` | function | [`fast_run_as_r00t.sh:78`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L78) | `` |
| `check_sudo` | function | [`fast_run_as_r00t.sh:87`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L87) | `` |
| `ensure_gum` | function | [`fast_run_as_r00t.sh:67`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L67) | `` |
| `err_box` | function | [`fast_run_as_r00t.sh:33`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L33) | `` |
| `kill_stale_c2` | function | [`fast_run_as_r00t.sh:166`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L166) | `` |
| `log` | function | [`fast_run_as_r00t.sh:31`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L31) | `` |
| `parse_args` | function | [`fast_run_as_r00t.sh:96`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L96) | `` |
| `spin` | function | [`fast_run_as_r00t.sh:32`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L32) | `` |
| `start_chown_watcher` | function | [`fast_run_as_r00t.sh:145`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L145) | `` |
| `t_lazyown` | function | [`fast_run_as_r00t.sh:121`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L121) | `` |
| `t_priv_user` | function | [`fast_run_as_r00t.sh:134`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L134) | `` |
| `t_send` | function | [`fast_run_as_r00t.sh:114`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/fast_run_as_r00t.sh#L114) | `` |
| `download_file` | function | [`install.sh:251`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L251) | `` |
| `ensure_gum` | function | [`install.sh:128`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L128) | `` |
| `generate_certificates` | function | [`install.sh:274`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L274) | `` |
| `install_encoder_module` | function | [`install.sh:263`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L263) | `` |
| `install_external_storage` | function | [`install.sh:218`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L218) | `` |
| `install_external_tools` | function | [`install.sh:150`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L150) | `` |
| `install_lazyownbt` | function | [`install.sh:231`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L231) | `` |
| `install_ollama` | function | [`install.sh:206`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L206) | `` |
| `install_python_environment` | function | [`install.sh:165`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L165) | `` |
| `install_system_packages` | function | [`install.sh:139`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L139) | `` |
| `log` | function | [`install.sh:88`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L88) | `` |
| `main` | function | [`install.sh:310`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L310) | `` |
| `seed_payload_config` | function | [`install.sh:281`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L281) | `` |
| `spin_run` | function | [`install.sh:98`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L98) | `` |
| `usage` | function | [`install.sh:49`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L49) | `` |
| `verify_installation` | function | [`install.sh:294`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/install.sh#L294) | `` |
| `main` | function | [`key.py:10`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/key.py#L10) | `def main()` |
| `Alert` | class | [`lazy_sentinel4.py:269`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L269) | `class Alert` |
| `App` | class | [`lazy_sentinel4.py:542`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L542) | `class App(Cmd)` |
| `Database` | class | [`lazy_sentinel4.py:212`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L212) | `class Database` |
| `LazySentinel` | class | [`lazy_sentinel4.py:338`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L338) | `class LazySentinel` |
| `LazySentinelHandler` | class | [`lazy_sentinel4.py:300`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L300) | `class LazySentinelHandler(FileSystemEventHandler)` |
| `RAGManager` | class | [`lazy_sentinel4.py:56`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L56) | `class RAGManager` |
| `__init__` | method | [`lazy_sentinel4.py:59`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L59) | `def __init__(self, model_name, cache_size)` |
| `__init__` | method | [`lazy_sentinel4.py:213`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L213) | `def __init__(self, db_path)` |
| `__init__` | method | [`lazy_sentinel4.py:272`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L272) | `def __init__(self, alert_type, details, severity)` |
| `__init__` | method | [`lazy_sentinel4.py:301`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L301) | `def __init__(self, lazysentinel)` |
| `__init__` | method | [`lazy_sentinel4.py:339`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L339) | `def __init__(self, app, popup_queue, watch_dir, excluded_files, min_file_size)` |
| `__init__` | method | [`lazy_sentinel4.py:543`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L543) | `def __init__(self)` |
| `chunk_text` | method | [`lazy_sentinel4.py:359`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L359) | `def chunk_text(self, text, chunk_size)` |
| `complete_rag_add` | method | [`lazy_sentinel4.py:679`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L679) | `def complete_rag_add(self, text, line, begidx, endidx)` |
| `complete_rag_bulk_add` | method | [`lazy_sentinel4.py:686`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L686) | `def complete_rag_bulk_add(self, text, line, begidx, endidx)` |
| `display_toastr` | method | [`lazy_sentinel4.py:557`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L557) | `def display_toastr(self, file_name, relevant_info, commands, details, severity, duration)` |
| `do_debug` | method | [`lazy_sentinel4.py:595`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L595) | `def do_debug(self, arg)` |
| `do_quit` | method | [`lazy_sentinel4.py:591`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L591) | `def do_quit(self, arg)` |
| `do_rag_add` | method | [`lazy_sentinel4.py:612`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L612) | `def do_rag_add(self, arg)` |
| `do_rag_bulk_add` | method | [`lazy_sentinel4.py:639`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L639) | `def do_rag_bulk_add(self, arg)` |
| `do_rag_query` | method | [`lazy_sentinel4.py:604`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L604) | `def do_rag_query(self, arg)` |
| `do_rag_search` | method | [`lazy_sentinel4.py:658`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L658) | `def do_rag_search(self, arg)` |
| `do_rag_status` | method | [`lazy_sentinel4.py:627`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L627) | `def do_rag_status(self, arg)` |
| `do_rag_toggle` | method | [`lazy_sentinel4.py:634`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L634) | `def do_rag_toggle(self, arg)` |
| `execute` | method | [`lazy_sentinel4.py:241`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L241) | `def execute(self, query, params)` |
| `get_cache_key` | method | [`lazy_sentinel4.py:83`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L83) | `def get_cache_key(self, content)` |
| `get_knowledge_base_stats` | method | [`lazy_sentinel4.py:189`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L189) | `def get_knowledge_base_stats(self)` |
| `initialize` | method | [`lazy_sentinel4.py:217`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L217) | `def initialize(self)` |
| `initialize_cache_table` | method | [`lazy_sentinel4.py:71`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L71) | `def initialize_cache_table(self)` |
| `insert` | method | [`lazy_sentinel4.py:253`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L253) | `def insert(self, query, params)` |
| `invalidate_cache` | method | [`lazy_sentinel4.py:175`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L175) | `def invalidate_cache(self, file_path)` |
| `is_text_file` | method | [`lazy_sentinel4.py:304`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L304) | `def is_text_file(self, file_path)` |
| `load_existing_vectorstore` | method | [`lazy_sentinel4.py:86`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L86) | `def load_existing_vectorstore(self)` |
| `ollama_llm` | method | [`lazy_sentinel4.py:99`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L99) | `def ollama_llm(self, question, context)` |
| `on_created` | method | [`lazy_sentinel4.py:314`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L314) | `def on_created(self, event)` |
| `on_modified` | method | [`lazy_sentinel4.py:326`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L326) | `def on_modified(self, event)` |
| `parse_deepseek_response` | method | [`lazy_sentinel4.py:376`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L376) | `def parse_deepseek_response(self, response_text)` |
| `postcmd` | method | [`lazy_sentinel4.py:567`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L567) | `def postcmd(self, stop, line)` |
| `process_file` | method | [`lazy_sentinel4.py:420`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L420) | `def process_file(self, file_path)` |
| `process_file_to_rag` | method | [`lazy_sentinel4.py:113`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L113) | `def process_file_to_rag(self, file_path)` |
| `query_rag` | method | [`lazy_sentinel4.py:153`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L153) | `def query_rag(self, question)` |
| `sanitize_content` | function | [`lazy_sentinel4.py:45`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L45) | `def sanitize_content(text)` |
| `save_to_db` | method | [`lazy_sentinel4.py:286`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L286) | `def save_to_db(self, db)` |
| `select_relevant_chunk` | method | [`lazy_sentinel4.py:362`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L362) | `def select_relevant_chunk(self, file_content, chunks)` |
| `show_popup` | method | [`lazy_sentinel4.py:402`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L402) | `def show_popup(self, file_name, relevant_info, commands, details)` |
| `stop` | method | [`lazy_sentinel4.py:536`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L536) | `def stop(self)` |
| `to_dict` | method | [`lazy_sentinel4.py:278`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazy_sentinel4.py#L278) | `def to_dict(self)` |
| `CustomDNSResolver` | class | [`lazyc2.py:1862`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L1862) | `class CustomDNSResolver(BaseResolver)` |
| `Handler` | class | [`lazyc2.py:747`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L747) | `class Handler(FileSystemEventHandler)` |
| `User` | class | [`lazyc2.py:3298`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L3298) | `class User(UserMixin)` |
| `_JsonLogFormatter` | class | [`lazyc2.py:460`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L460) | `class _JsonLogFormatter(Formatter)` |
| `_LazyShellProxy` | class | [`lazyc2.py:2915`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L2915) | `class _LazyShellProxy` |
| `__getattr__` | function | [`lazyc2.py:2895`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L2895) | `def __getattr__(name)` |
| `__getattr__` | method | [`lazyc2.py:2927`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L2927) | `def __getattr__(self, name)` |
| `__init__` | method | [`lazyc2.py:3299`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L3299) | `def __init__(self, user_data)` |
| `__setattr__` | method | [`lazyc2.py:2931`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L2931) | `def __setattr__(self, name, value)` |
| `_add_security_headers` | function | [`lazyc2.py:2758`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L2758) | `def _add_security_headers(response)` |
| `_api_data_inner` | function | [`lazyc2.py:5049`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L5049) | `def _api_data_inner()` |
| `_append_beacon_record` | function | [`lazyc2.py:1379`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L1379) | `def _append_beacon_record(record)` |
| `_basic_authenticated` | function | [`lazyc2.py:1543`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L1543) | `def _basic_authenticated()` |
| `_beacon_capabilities` | function | [`lazyc2.py:7389`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L7389) | `def _beacon_capabilities(beacon_type)` |
| `_beacon_menu_bofs` | function | [`lazyc2.py:7405`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L7405) | `def _beacon_menu_bofs(capabilities)` |
| `_beacon_menu_playbooks` | function | [`lazyc2.py:7421`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L7421) | `def _beacon_menu_playbooks()` |
| `_beacon_records_path` | function | [`lazyc2.py:1271`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L1271) | `def _beacon_records_path(client_id)` |
| `_beacon_signature_guard` | function | [`lazyc2.py:3703`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L3703) | `def _beacon_signature_guard()` |
| `_behavioral_risk_prompt` | function | [`lazyc2.py:2516`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L2516) | `def _behavioral_risk_prompt(event)` |
| `_bg_cred_reuse` | function | [`lazyc2.py:4129`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L4129) | `def _bg_cred_reuse(_ip)` |
| `_bootstrap_initial_admin` | function | [`lazyc2.py:2995`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L2995) | `def _bootstrap_initial_admin()` |
| `_build_privesc_command` | function | [`lazyc2.py:3674`](https://github.com/grisuno/LazyOwn/blob/53fa09d490364d755e145f9cb952e3b27562d712/lazyc2.py#L3674) | `def _build_privesc_command(platform)` |

Next: [SYMBOLS_p9.md](Agent-SYMBOLS_p9)
