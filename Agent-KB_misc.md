# Subsystem: misc

## external/install_external.sh
- Doc: Nombre del script: download_resources.sh Autor: Gris Iscomeback Correo electrónico...
- Layer: utility
- Language: sh
- Symbols:
  - `download` (function, line 18)
  - `ctrl_c` (function, line 13)

## gyms/docker/php2shell/www/index.php
- Layer: utility
- Language: php

## modules/legacy/__init__.py
- Doc: Backward-compatibility shims for deprecated scripts.
- Layer: utility
- Language: py

## modules/scripts/clean_history.sh
- Layer: utility
- Language: sh

## source/conf.py
- Doc: Configuration file for the Sphinx documentation builder.
- Layer: utility
- Language: py

## static/hexabot/hexabot-spinner.js
- Layer: utility
- Language: js
- Symbols:
  - `radialTexture` (function, line 209)
  - `createHexabotSpinner` (function, line 223)
  - `rand` (function, line 46)
  - `clamp` (function, line 47)
  - `setHappy` (function, line 365)
  - `ndc` (function, line 371)
  - `now` (function, line 375)
  - `onDown` (function, line 377)
  - `onMove` (function, line 395)
  - `onUp` (function, line 407)
  - `resize` (function, line 423)
  - `loop` (function, line 439)
  - `Terminal` (class, line 49)
  - `constructor` (method, line 50)
  - `push` (method, line 84)
  - `log` (method, line 92)
  - `run` (method, line 94)
  - `setProgress` (method, line 96)
  - `startCommand` (method, line 102)
  - `update` (method, line 107)
  - `colorFor` (method, line 139)
  - `drawPrompt` (method, line 146)
  - `draw` (method, line 152)
  - `dispose` (method, line 206)
- Depends on: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/assign.py), [`core/prompt.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/prompt.py)

## static/js/loop_console/common.js
- Doc: Loop Console shared helpers: fetch with CSRF, formatting, task pickers.
- Layer: utility
- Language: js
- Symbols:
  - `token` (function, line 5)
  - `param` (function, line 14)
  - `taskFromUrl` (function, line 19)
  - `esc` (function, line 23)
  - `fmtTs` (function, line 32)
  - `get` (function, line 40)
  - `post` (function, line 51)
  - `setText` (function, line 67)
  - `show` (function, line 74)
  - `error` (function, line 81)
  - `toTaskUrl` (function, line 88)
  - `bindTaskPicker` (function, line 92)
  - `sevClass` (function, line 105)
- Depends on: [`cli/show.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/show.py)
- Imported by: [`cli/exploration.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/exploration.py)
