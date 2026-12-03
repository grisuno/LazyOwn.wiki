# Subsystem: c2_channels

## modules/c2_channels/__init__.py
- Doc: C2 channel plugins: operator chat platforms as C2 transports.
- Layer: utility
- Language: py
- Depends on: [`modules/c2_channels/base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_channels/base.py)
- Imported by: [`tests/test_c2_channels.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_c2_channels.py)

## modules/c2_channels/base.py
- Doc: HTTP transport base for C2 channels.
- Layer: utility
- Language: py
- Symbols:
  - `HttpC2Channel` (class, line 28) `class HttpC2Channel`
  - `message` (function, line 98) `def message(channel, sender, text)`
  - `default_transport` (function, line 103) `def default_transport()`
  - `__init__` (method, line 40) `def __init__(self, config)`
  - `_resolve_credentials` (method, line 45) `def _resolve_credentials(self)`
  - `_send_request` (method, line 49) `def _send_request(self, text)`
  - `_poll_request` (method, line 53) `def _poll_request(self, limit)`
  - `send` (method, line 57) `def send(self, text)`
  - `poll` (method, line 79) `def poll(self)`
- Depends on: [`core/protocols.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/protocols.py)
- Imported by: [`modules/c2_channels/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_channels/__init__.py), [`modules/c2_channels/discord.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_channels/discord.py), [`modules/c2_channels/slack.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_channels/slack.py), [`modules/c2_channels/telegram.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_channels/telegram.py)

## modules/c2_channels/discord.py
- Doc: Discord channel adapter (Bot REST API, no gateway dependency).
- Layer: utility
- Language: py
- Symbols:
  - `DiscordC2Channel` (class, line 18) `class DiscordC2Channel(HttpC2Channel)`
  - `__init__` (method, line 23) `def __init__(self, config)`
  - `_resolve_credentials` (method, line 30) `def _resolve_credentials(self)`
  - `_headers` (method, line 36) `def _headers(self)`
  - `_send_request` (method, line 42) `def _send_request(self, text)`
  - `_poll_request` (method, line 54) `def _poll_request(self, limit)`
- Depends on: [`core/protocols.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/protocols.py), [`modules/c2_channels/base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_channels/base.py)
- Imported by: [`discord_c2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/discord_c2.py)

## modules/c2_channels/slack.py
- Doc: Slack channel adapter (Web API over plain HTTPS).
- Layer: utility
- Language: py
- Symbols:
  - `SlackC2Channel` (class, line 19) `class SlackC2Channel(HttpC2Channel)`
  - `__init__` (method, line 24) `def __init__(self, config)`
  - `_resolve_credentials` (method, line 30) `def _resolve_credentials(self)`
  - `_headers` (method, line 35) `def _headers(self)`
  - `_send_request` (method, line 38) `def _send_request(self, text)`
  - `_poll_request` (method, line 46) `def _poll_request(self, limit)`
- Depends on: [`core/protocols.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/protocols.py), [`modules/c2_channels/base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_channels/base.py)

## modules/c2_channels/telegram.py
- Doc: Telegram channel adapter (Bot API over plain HTTPS).
- Layer: utility
- Language: py
- Symbols:
  - `TelegramC2Channel` (class, line 18) `class TelegramC2Channel(HttpC2Channel)`
  - `__init__` (method, line 23) `def __init__(self, config)`
  - `_resolve_credentials` (method, line 29) `def _resolve_credentials(self)`
  - `_send_request` (method, line 34) `def _send_request(self, text)`
  - `_poll_request` (method, line 41) `def _poll_request(self, limit)`
- Depends on: [`core/protocols.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/protocols.py), [`modules/c2_channels/base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/c2_channels/base.py)
- Imported by: [`telegram_c2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/telegram_c2.py), [`telegram_hermes.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/telegram_hermes.py), [`tests/_c2_channel_fakes.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/_c2_channel_fakes.py)
