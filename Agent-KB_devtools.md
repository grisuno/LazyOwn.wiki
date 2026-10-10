# Subsystem: devtools

## scripts/devtools/command_audit.py
- Doc: Audit every registered shell command for dispatch and parser errors.
- Layer: utility
- Language: py
- Symbols:
  - `AuditConfig` (class, line 25) `class AuditConfig`
  - `argparser_commands` (method, line 40) `def argparser_commands(config)`
  - `audit` (method, line 65) `def audit(config)`
  - `main` (method, line 105) `def main(argv)`
- Depends on: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/lazyown.py)

## scripts/devtools/core_smoke.py
- Doc: Smoke check for the public surfaces documented in CORE.md.
- Layer: utility
- Language: py
- Symbols:
  - `SmokeConfig` (class, line 20) `class SmokeConfig`
  - `check_surfaces` (method, line 64) `def check_surfaces(config)`
  - `check_calls` (method, line 81) `def check_calls()`
  - `main` (method, line 118) `def main()`
- Depends on: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/core/hardening.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/core/payload_schema.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/db.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/killchain.py), [`modules/payload_factory.py`](https://github.com/grisuno/LazyOwn/blob/f888cc8541c00c91109fe7af7a3ec5228be576b4/modules/payload_factory.py)
