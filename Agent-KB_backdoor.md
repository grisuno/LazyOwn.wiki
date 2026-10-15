# Subsystem: backdoor

## modules/backdoor/backdoor.c
- Layer: utility
- Language: c
- Symbols:
  - `bootRun` (function, line 18) `int bootRun()`
  - `str_cut` (function, line 49) `char *
str_cut(char str[], int slice_from, int slice_to)`
  - `Shell` (function, line 84) `void Shell()`
  - `WinMain` (function, line 125) `int APIENTRY WinMain(HINSTANCE hInstance, HINSTANCE hPrev, LPSTR lpCmdLine, int nCmdShow)`
  - `bzero` (macro, line 14) `#define bzero(p, size)`
- Depends on: [`modules/backdoor/keylogger.h`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/modules/backdoor/keylogger.h)

## modules/backdoor/keylogger.h
- Layer: utility
- Language: h
- Symbols:
  - `logg` (function, line 1) `DWORD WINAPI logg(LPVOID lpParam)`
- Imported by: [`modules/backdoor/backdoor.c`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/modules/backdoor/backdoor.c)

## modules/backdoor/server.c
- Layer: utility
- Language: c
- Symbols:
  - `main` (function, line 10) `int main()`
- Imported by: [`cli/commands/dns_exfil.py`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/cli/commands/dns_exfil.py), [`cli/commands/phishing_wizard.py`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/cli/commands/phishing_wizard.py), [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/contrib/legacy/lazygalazy.py), [`contrib/legacy/lazyhttpreverseshell.py`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/contrib/legacy/lazyhttpreverseshell.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/lazyc2.py), [`modules/lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/modules/lazy_proxy.py), [`modules/lazyown_bprfuzzer.py`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/modules/lazyown_bprfuzzer.py), [`skills/hermes-lazyown/mcp_server.py`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/skills/hermes-lazyown/mcp_server.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/skills/lazyown_mcp.py), [`skills/lazyown_mcp_opencode.py`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/skills/lazyown_mcp_opencode.py), [`tests/test_lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/tests/test_lazy_proxy.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6d143fab3eb8a763762c3dd655d6458e652bcd67/utils.py)
