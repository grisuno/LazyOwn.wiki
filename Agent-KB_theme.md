# Subsystem: theme

## lazygui/theme/__init__.py
- Doc: Theme subsystem.
- Layer: utility
- Language: py
- Depends on: [`lazygui/theme/manager.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/manager.py), [`lazygui/theme/qss_builder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/qss_builder.py), [`lazygui/theme/tokens.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/tokens.py)

## lazygui/theme/animations.py
- Doc: Reusable Qt animation helpers for the operator console.
- Layer: utility
- Language: py
- Symbols:
  - `fade_rise_in` (function, line 26) `def fade_rise_in(widget, constants)`
  - `fade_out_then` (function, line 57) `def fade_out_then(widget, constants, finished)`
  - `pulse` (function, line 79) `def pulse(widget, constants)`
  - `fade_window_in` (function, line 100) `def fade_window_in(window, constants)`
  - `_opacity_animation` (function, line 119) `def _opacity_animation(widget, start, end, duration)`
  - `_position_animation` (function, line 133) `def _position_animation(widget, end, duration, offset_px)`
- Depends on: [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py)
- Imported by: [`lazygui/widgets/toast.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/widgets/toast.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/windows/main_window.py), [`tests/test_lazygui_animations.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_lazygui_animations.py)

## lazygui/theme/manager.py
- Doc: Theme registry and runtime application of stylesheets.
- Layer: utility
- Language: py
- Symbols:
  - `ThemeManager` (class, line 26) `class ThemeManager(QObject)`
  - `__init__` (method, line 31) `def __init__(self, constants, settings, application, palettes, parent)`
  - `active_tokens` (method, line 57) `def active_tokens(self)`
  - `active_id` (method, line 64) `def active_id(self)`
  - `available` (method, line 68) `def available(self)`
  - `apply_initial` (method, line 72) `def apply_initial(self)`
  - `apply` (method, line 80) `def apply(self, identifier)`
  - `cycle` (method, line 93) `def cycle(self)`
  - `_apply_to_application` (method, line 103) `def _apply_to_application(self, tokens)`
  - `_build_qpalette` (method, line 109) `def _build_qpalette(tokens)`
- Depends on: [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py), [`lazygui/config/settings.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/settings.py), [`lazygui/theme/palettes/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/palettes/__init__.py), [`lazygui/theme/qss_builder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/qss_builder.py), [`lazygui/theme/tokens.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/tokens.py)
- Imported by: [`lazygui/app.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/app.py), [`lazygui/theme/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/__init__.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/windows/main_window.py)

## lazygui/theme/qss_builder.py
- Doc: Builds a Qt stylesheet string from :class:`ThemeTokens`.
- Layer: infrastructure
- Language: py
- Symbols:
  - `QssBuilder` (class, line 16) `class QssBuilder`
  - `build` (method, line 21) `def build(self, tokens)`
  - `_font_stack` (method, line 39) `def _font_stack(stack)`
- Depends on: [`lazygui/config/constants.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/config/constants.py), [`lazygui/theme/tokens.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/tokens.py)
- Imported by: [`lazygui/theme/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/__init__.py), [`lazygui/theme/manager.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/manager.py)

## lazygui/theme/tokens.py
- Doc: Design tokens describing a single theme.
- Layer: utility
- Language: py
- Symbols:
  - `ThemeTokens` (class, line 14) `class ThemeTokens`
- Imported by: [`lazygui/theme/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/__init__.py), [`lazygui/theme/manager.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/manager.py), [`lazygui/theme/palettes/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/palettes/__init__.py), [`lazygui/theme/palettes/catppuccin_mocha.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/palettes/catppuccin_mocha.py), [`lazygui/theme/palettes/cobalt_clone.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/palettes/cobalt_clone.py), [`lazygui/theme/palettes/gruvbox_dark.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/palettes/gruvbox_dark.py), [`lazygui/theme/palettes/solarized_light.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/palettes/solarized_light.py), [`lazygui/theme/palettes/tactical_green.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/palettes/tactical_green.py), [`lazygui/theme/palettes/tokyo_night.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/palettes/tokyo_night.py), [`lazygui/theme/qss_builder.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/theme/qss_builder.py), [`lazygui/windows/main_window.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazygui/windows/main_window.py)
