# Subsystem: terminal

## lazyc2/terminal/__init__.py
- Doc: Terminal namespaces for the C2 server.
- Layer: utility
- Language: py
- Depends on: [`lazyc2/terminal/glue.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/terminal/glue.py)

## lazyc2/terminal/glue.py
- Doc: Socket.IO terminal glue for the C2 web terminal.
- Layer: presentation
- Language: py
- Symbols:
  - `set_winsize` (function, line 27) `def set_winsize(fd, row, col, xpix, ypix)`
  - `register_terminal_glue` (function, line 41) `def register_terminal_glue(socketio)`
  - `_debug` (function, line 66) `def _debug(message)`
  - `listener_connect` (function, line 73) `def listener_connect()`
  - `listener_disconnect` (function, line 82) `def listener_disconnect()`
  - `read_and_forward_pty_output` (function, line 88) `def read_and_forward_pty_output()`
  - `pty_input` (function, line 109) `def pty_input(data)`
  - `resize` (function, line 122) `def resize(data)`
  - `pty_connect` (function, line 133) `def pty_connect()`
  - `handle_input` (function, line 161) `def handle_input(data)`
  - `listener_command` (function, line 182) `def listener_command(msg)`
  - `terminal` (function, line 194) `def terminal()`
  - `terminal_connect` (function, line 203) `def terminal_connect()`
  - `terminal_disconnect` (function, line 211) `def terminal_disconnect()`
  - `terminal_input` (function, line 220) `def terminal_input(data)`
  - `terminal_command` (function, line 233) `def terminal_command(data)`
  - `terminal_resize` (function, line 247) `def terminal_resize(data)`
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2.py), [`lazyc2/terminal/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2/terminal/__init__.py)
