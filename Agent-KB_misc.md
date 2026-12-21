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

## modules/_kyber/__init__.py
- Doc: Vendored ML-KEM fallback (kyber-py 1.2.0, MIT/Apache-2.0).
- Layer: utility
- Language: py

## modules/_kyber/kyber_py/__init__.py
- Layer: utility
- Language: py

## modules/legacy/__init__.py
- Doc: Backward-compatibility shims for deprecated scripts.
- Layer: utility
- Language: py

## modules/llm/__init__.py
- Doc: Prompt builder namespace.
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
- Depends on: [`cli/assign.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/assign.py)

## tla/check.sh
- Doc: Model-check every TLA+ spec in this directory with TLC.
- Layer: utility
- Language: sh
- Symbols:
  - `check` (function, line 10)
- Imported by: [`static/js/vis-network-9.1.2.min.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/vis-network-9.1.2.min.js), [`static/js/vis-network.min.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/vis-network.min.js)
