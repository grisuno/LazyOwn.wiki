# Subsystem: backdoor

## modules/backdoor/backdoor.c
- Layer: utility
- Language: c
- Symbols:
  - `bootRun` (function, line 22) `int bootRun()`
  - `str_cut` (function, line 53) `char *
str_cut(char str[], int slice_from, int slice_to)`
  - `Shell` (function, line 88) `void Shell()`
  - `WinMain` (function, line 129) `int APIENTRY WinMain(HINSTANCE hInstance, HINSTANCE hPrev, LPSTR lpCmdLine, int nCmdShow)`
  - `bzero` (macro, line 14) `#define bzero(p, size)`
  - `RUNKEY_NAME` (macro, line 17) `#define RUNKEY_NAME`
- Depends on: [`modules/backdoor/keylogger.h`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/backdoor/keylogger.h)

## modules/backdoor/keylogger.h
- Layer: utility
- Language: h
- Symbols:
  - `logg` (function, line 1) `DWORD WINAPI logg(LPVOID lpParam)`
- Imported by: [`modules/backdoor/backdoor.c`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/backdoor/backdoor.c)

## modules/backdoor/server.c
- Layer: utility
- Language: c
- Symbols:
  - `main` (function, line 10) `int main()`
- Imported by: [`cli/commands/dns_exfil.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/dns_exfil.py), [`cli/commands/phishing_wizard.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/phishing_wizard.py), [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazygalazy.py), [`contrib/legacy/lazyhttpreverseshell.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/contrib/legacy/lazyhttpreverseshell.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2.py), [`modules/browser_sync.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/browser_sync.py), [`modules/lazy_oob.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_oob.py), [`modules/lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_proxy.py), [`modules/lazyown_bprfuzzer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazyown_bprfuzzer.py), [`skills/hermes-lazyown/mcp_server.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hermes-lazyown/mcp_server.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py), [`skills/lazyown_mcp_opencode.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp_opencode.py), [`tests/test_behavior_id.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_behavior_id.py), [`tests/test_c2_health_probe.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_c2_health_probe.py), [`tests/test_lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_proxy.py), [`tests/test_webshell_session.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_webshell_session.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py)
