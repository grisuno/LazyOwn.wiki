# Subsystem: commands (page 5 of 5)
Previous: [KB_commands_p4.md](Agent-KB_commands_p4)

## cli/commands/ux.py
- Doc: Usability commands: hud, undo, config_diff, cheat, suggest.
- Layer: utility
- Language: py
- Symbols:
  - `UxCommandSet` (class, line 39) `class UxCommandSet(LazyOwnCommandSet)`
  - `do_hud` (method, line 46) `def do_hud(self, line)`
  - `do_undo` (method, line 85) `def do_undo(self, line)`
  - `do_config_diff` (method, line 115) `def do_config_diff(self, line)`
  - `do_cheat` (method, line 140) `def do_cheat(self, line)`
  - `do_toast` (method, line 167) `def do_toast(self, line)`
  - `do_suggest` (method, line 261) `def do_suggest(self, line)`
  - `_candidate_commands` (method, line 281) `def _candidate_commands(self)`
  - `_find_cheat_section` (method, line 298) `def _find_cheat_section(query)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`cli/config_history.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/config_history.py), [`cli/fuzzy_match.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/fuzzy_match.py), [`cli/output_mode.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/output_mode.py), [`cli/session_hud.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/session_hud.py), [`cli/toast_bus.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/toast_bus.py), [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/config.py), [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/console.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/verb_admin.py
- Doc: Operator administration of the autonomous-loop verb catalog.
- Layer: utility
- Language: py
- Symbols:
  - `VerbAdminConfig` (class, line 23) `class VerbAdminConfig`
  - `_row_text` (function, line 35) `def _row_text(entry)`
  - `VerbCommandSet` (class, line 45) `class VerbCommandSet(LazyOwnCommandSet)`
  - `do_verb` (method, line 52) `def do_verb(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/verb_catalog.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/verb_catalog.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/voidbox_gym.py
- Doc: VoidBox gym CLI command set — Windows-sandbox behavioural triage.
- Layer: utility
- Language: py
- Symbols:
  - `VoidBoxGymCommandSet` (class, line 17) `class VoidBoxGymCommandSet(LazyOwnCommandSet)`
  - `do_voidbox` (method, line 24) `def do_voidbox(self, line)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/voidbox_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/voidbox_gym.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

## cli/commands/winbox_gym.py
- Doc: WinBox lab CommandSet — VM lifecycle, guest execution and gym matrix.
- Layer: utility
- Language: py
- Symbols:
  - `WinboxCommandSet` (class, line 44) `class WinboxCommandSet(LazyOwnCommandSet)`
  - `_extract_flag` (function, line 515) `def _extract_flag(args, flag)`
  - `_extract_bool` (function, line 538) `def _extract_bool(args, flag)`
  - `do_winbox` (method, line 51) `def do_winbox(self, line)`
  - `_overview` (method, line 121) `def _overview(self)`
  - `_bootstrap` (method, line 127) `def _bootstrap(self)`
  - `_status` (method, line 151) `def _status(self)`
  - `_lifecycle` (method, line 178) `def _lifecycle(self, action, rest)`
  - `_lab_ready` (method, line 200) `def _lab_ready(self, rest)`
  - `_exec` (method, line 234) `def _exec(self, rest)`
  - `_interactive_passthrough` (method, line 268) `def _interactive_passthrough(self, action, rest)`
  - `_tools` (method, line 281) `def _tools(self, rest)`
  - `_upload` (method, line 292) `def _upload(self, rest)`
  - `_eventlogs` (method, line 302) `def _eventlogs(self, rest)`
  - `_net` (method, line 309) `def _net(self, rest)`
  - `_defense` (method, line 325) `def _defense(self, tool, rest)`
  - `_snapshot` (method, line 341) `def _snapshot(self, rest)`
  - `_resolve` (method, line 363) `def _resolve(self, rest)`
  - `_gym` (method, line 382) `def _gym(self, rest)`
  - `_gym_matrix` (method, line 419) `def _gym_matrix(self, action, rest)`
  - `_confirmed` (method, line 502) `def _confirmed(self, rest)`
  - `_lab_notify` (function, line 215) `def _lab_notify(message)`
- Depends on: [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_registry.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py)

