# Subsystem: listeners

## lazyc2/listeners/__init__.py
- Doc: Listener management contracts for the C2 server.
- Layer: utility
- Language: py
- Depends on: [`lazyc2/listeners/blueprint.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/listeners/blueprint.py)
- Imported by: [`lazyc2/blueprints/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/blueprints/__init__.py)

## lazyc2/listeners/blueprint.py
- Doc: REST blueprint for C2 listener management.
- Layer: presentation
- Language: py
- Symbols:
  - `_manager` (function, line 18) `def _manager()`
  - `api_listeners` (function, line 25) `def api_listeners()`
  - `api_listeners_create` (function, line 32) `def api_listeners_create()`
  - `api_listeners_start` (function, line 48) `def api_listeners_start(listener_id)`
  - `api_listeners_stop` (function, line 56) `def api_listeners_stop(listener_id)`
  - `api_listeners_delete` (function, line 64) `def api_listeners_delete(listener_id)`
- Depends on: [`lazyc2/security/auth.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/security/auth.py)
- Imported by: [`lazyc2/listeners/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/listeners/__init__.py)
