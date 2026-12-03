# Subsystem: beacons

## lazyc2/beacons/__init__.py
- Doc: Beacon domain contracts for the LazyOwn C2 server.
- Layer: utility
- Language: py
- Depends on: [`lazyc2/beacons/service.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/beacons/service.py), [`lazyc2/beacons/store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/beacons/store.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2.py), [`tests/test_beacons_store.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_beacons_store.py)

## lazyc2/beacons/service.py
- Doc: Beacon command/result service for the C2 server.
- Layer: presentation
- Language: py
- Symbols:
  - `BeaconRuntime` (class, line 66) `class BeaconRuntime`
  - `extract_first_ip` (function, line 108) `def extract_first_ip(raw)`
  - `looks_like_credential` (function, line 122) `def looks_like_credential(value)`
  - `normalise_platform` (function, line 139) `def normalise_platform(raw_platform)`
  - `_try_copy_privesc_tool` (function, line 149) `def _try_copy_privesc_tool(platform, sessions_dir)`
  - `build_privesc_command` (function, line 167) `def build_privesc_command(platform, config, sessions_dir)`
  - `_queue_commands` (function, line 196) `def _queue_commands(rt, client_id, commands)`
  - `first_checkin` (function, line 213) `def first_checkin(rt, client_id)`
  - `send_command` (function, line 259) `def send_command(rt, client_id)`
  - `publish_shell_engagement` (function, line 302) `def publish_shell_engagement(rt, client_id, primary_ip, hostname, user, platform)`
  - `ingest_beacon_output` (function, line 358) `def ingest_beacon_output(rt, ips, hostname, command, output, user, raw_os)`
  - `_record_ground_truth_os` (function, line 422) `def _record_ground_truth_os(rt, primary_ip, os_id, os_name)`
  - `_emit_beacon_output_event` (function, line 456) `def _emit_beacon_output_event(primary_ip, command, user)`
  - `_register_hook_handlers` (function, line 477) `def _register_hook_handlers(rt, hook_engine)`
  - `_ingest_recon_results` (function, line 509) `def _ingest_recon_results(rt, hook_engine, client_id, primary_ip, hostname, user, discovered_ips, result_portscan)`
  - `_queue_first_checkin_tasks` (function, line 553) `def _queue_first_checkin_tasks(rt, client_id, platform)`
  - `_check_root_privileges` (function, line 575) `def _check_root_privileges(hook_engine, hctx, primary_ip, output, user)`
  - `_suggest_credential_reuse` (function, line 601) `def _suggest_credential_reuse(primary_ip)`
  - `run_conditional_hooks` (function, line 619) `def run_conditional_hooks(rt, client_id, primary_ip, hostname, user, platform, command, output, result_pwd...`
  - `receive_result` (function, line 719) `def receive_result(rt, client_id)`
  - `_publish` (function, line 317) `def _publish()`
  - `_ingest` (function, line 376) `def _ingest()`
  - `_queue_beacon_cmd` (function, line 484) `def _queue_beacon_cmd(action, ctx)`
  - `_suggest` (function, line 607) `def _suggest()`
- Depends on: [`modules/beacon_recon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/beacon_recon.py), [`modules/bsb_compat.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/bsb_compat.py), [`modules/conditional_hooks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/conditional_hooks.py), [`modules/credential_reuse.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/credential_reuse.py), [`modules/event_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/event_bus.py), [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/event_engine.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/killchain.py), [`modules/security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/security_sanitizers.py), [`modules/state_manager.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/state_manager.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py), [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_facts.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2.py), [`lazyc2/beacons/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/beacons/__init__.py)

## lazyc2/beacons/store.py
- Doc: Beacon queue, history and recon-state storage for the C2 server.
- Layer: data_access
- Language: py
- Symbols:
  - `BeaconPathError` (class, line 42) `class BeaconPathError(ValueError)`
  - `BeaconStore` (class, line 47) `class BeaconStore`
  - `__post_init__` (method, line 60) `def __post_init__(self)`
  - `_root` (method, line 64) `def _root(self)`
  - `_safe_id` (method, line 67) `def _safe_id(self, client_id)`
  - `_confined` (method, line 73) `def _confined(self, candidate)`
  - `queue_path` (method, line 80) `def queue_path(self, client_id)`
  - `load_queue` (method, line 97) `def load_queue(self, client_id)`
  - `save_queue` (method, line 124) `def save_queue(self, client_id, commands)`
  - `enqueue` (method, line 142) `def enqueue(self, client_id, command)`
  - `pop_next` (method, line 156) `def pop_next(self, client_id)`
  - `recon_state_dir` (method, line 174) `def recon_state_dir(self, client_id)`
  - `recon_state_path` (method, line 191) `def recon_state_path(self, client_id)`
  - `load_recon_state` (method, line 206) `def load_recon_state(self, client_id)`
  - `save_recon_state` (method, line 225) `def save_recon_state(self, client_id, state)`
  - `history_path` (method, line 243) `def history_path(self, client_id)`
  - `append_record` (method, line 255) `def append_record(self, record)`
  - `read_records` (method, line 270) `def read_records(self, client_id)`
  - `_write_json_atomic` (method, line 287) `def _write_json_atomic(path, payload)`
- Depends on: [`modules/beacon_history.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/beacon_history.py), [`modules/security_sanitizers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/security_sanitizers.py)
- Imported by: [`lazyc2/beacons/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2/beacons/__init__.py)
