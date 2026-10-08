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
- Depends on: [`modules/backdoor/keylogger.h`](https://github.com/grisuno/LazyOwn/blob/a8eff8fb28480cdb91e9c0d14a0b68eed9d9597b/modules/backdoor/keylogger.h)

## modules/backdoor/keylogger.h
- Layer: utility
- Language: h
- Symbols:
  - `logg` (function, line 1) `DWORD WINAPI logg(LPVOID lpParam)`
- Imported by: [`modules/backdoor/backdoor.c`](https://github.com/grisuno/LazyOwn/blob/a8eff8fb28480cdb91e9c0d14a0b68eed9d9597b/modules/backdoor/backdoor.c)

## modules/backdoor/server.c
- Layer: utility
- Language: c
- Symbols:
  - `main` (function, line 10) `int main()`
- Imported by: [`cli/commands/dns_exfil.py`](https://github.com/grisuno/LazyOwn/blob/a8eff8fb28480cdb91e9c0d14a0b68eed9d9597b/cli/commands/dns_exfil.py), [`cli/commands/phishing_wizard.py`](https://github.com/grisuno/LazyOwn/blob/a8eff8fb28480cdb91e9c0d14a0b68eed9d9597b/cli/commands/phishing_wizard.py), [`contrib/legacy/lazygalazy.py`](https://github.com/grisuno/LazyOwn/blob/a8eff8fb28480cdb91e9c0d14a0b68eed9d9597b/contrib/legacy/lazygalazy.py), [`contrib/legacy/lazyhttpreverseshell.py`](https://github.com/grisuno/LazyOwn/blob/a8eff8fb28480cdb91e9c0d14a0b68eed9d9597b/contrib/legacy/lazyhttpreverseshell.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/a8eff8fb28480cdb91e9c0d14a0b68eed9d9597b/lazyc2.py), [`modules/lazyown_bprfuzzer.py`](https://github.com/grisuno/LazyOwn/blob/a8eff8fb28480cdb91e9c0d14a0b68eed9d9597b/modules/lazyown_bprfuzzer.py), [`skills/hermes-lazyown/mcp_server.py`](https://github.com/grisuno/LazyOwn/blob/a8eff8fb28480cdb91e9c0d14a0b68eed9d9597b/skills/hermes-lazyown/mcp_server.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a8eff8fb28480cdb91e9c0d14a0b68eed9d9597b/skills/lazyown_mcp.py), [`skills/lazyown_mcp_opencode.py`](https://github.com/grisuno/LazyOwn/blob/a8eff8fb28480cdb91e9c0d14a0b68eed9d9597b/skills/lazyown_mcp_opencode.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/a8eff8fb28480cdb91e9c0d14a0b68eed9d9597b/utils.py)
