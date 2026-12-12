# API (page 23 of 30)
Previous: [API_p22.md](Agent-API_p22)

## modules/win_rootkit/backup.c
- `elp` (function) [`modules/win_rootkit/backup.c:66`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/backup.c#L66) `void elp()`
- `ensure_pid_file_exists` (function) [`modules/win_rootkit/backup.c:86`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/backup.c#L86) `void ensure_pid_file_exists()`
- `ensure_key_file_exists` (function) [`modules/win_rootkit/backup.c:123`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/backup.c#L123) `void ensure_key_file_exists()`
- `ensure_hide_file_exists` (function) [`modules/win_rootkit/backup.c:150`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/backup.c#L150) `void ensure_hide_file_exists()`
- `infect_command` (function) [`modules/win_rootkit/backup.c:179`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/backup.c#L179) `void infect_command()`
- `handle_client` (function) [`modules/win_rootkit/backup.c:204`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/backup.c#L204) `DWORD WINAPI handle_client(LPVOID client_socket)`
- `monitor_shell` (function) [`modules/win_rootkit/backup.c:430`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/backup.c#L430) `DWORD WINAPI monitor_shell(LPVOID data)`
- `main` (function) [`modules/win_rootkit/backup.c:540`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/backup.c#L540) `int main()`

## modules/win_rootkit/mrhyde.c
- `RunExperiment` (function) [`modules/win_rootkit/mrhyde.c:19`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L19) `void __cdecl RunExperiment()` -- Define the RunExperiment function
- `load_hidden_pids` (function) [`modules/win_rootkit/mrhyde.c:24`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L24) `void load_hidden_pids()`
- `load_hidden_files` (function) [`modules/win_rootkit/mrhyde.c:47`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L47) `void load_hidden_files()`
- `FindProcessId` (function) [`modules/win_rootkit/mrhyde.c:89`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L89) `DWORD FindProcessId(const char* processName)`
- `HideProcessByPID` (function) [`modules/win_rootkit/mrhyde.c:115`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L115) `void HideProcessByPID(DWORD pid)`
- `search_pid` (function) [`modules/win_rootkit/mrhyde.c:137`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L137) `BOOL search_pid()`
- `should_hide_pid` (function) [`modules/win_rootkit/mrhyde.c:147`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L147) `BOOL should_hide_pid(DWORD pid)`
- `should_hide_file` (function) [`modules/win_rootkit/mrhyde.c:161`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L161) `BOOL should_hide_file(const char* filename)`
- `HookedFindFirstFile` (function) [`modules/win_rootkit/mrhyde.c:171`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L171) `HANDLE WINAPI HookedFindFirstFile(LPCSTR lpFileName, LPWIN32_FIND_DATA lpFindFileData)` -- Hook para FindFirstFile
- `HookedFindNextFile` (function) [`modules/win_rootkit/mrhyde.c:180`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L180) `BOOL WINAPI HookedFindNextFile(HANDLE hFindFile, LPWIN32_FIND_DATA lpFindFileData)` -- Hook para FindNextFile
- `HookedCreateToolhelp32Snapshot` (function) [`modules/win_rootkit/mrhyde.c:189`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L189) `HANDLE WINAPI HookedCreateToolhelp32Snapshot(DWORD dwFlags, DWORD th32ProcessID)` -- Hook para CreateToolhelp32Snapshot
- `HookedProcess32First` (function) [`modules/win_rootkit/mrhyde.c:198`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L198) `BOOL WINAPI HookedProcess32First(HANDLE hSnapshot, LPPROCESSENTRY32 lppe)` -- Hook para Process32First
- `HookedProcess32Next` (function) [`modules/win_rootkit/mrhyde.c:210`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L210) `BOOL WINAPI HookedProcess32Next(HANDLE hSnapshot, LPPROCESSENTRY32 lppe)` -- Hook para Process32Next
- `HookFunctions` (function) [`modules/win_rootkit/mrhyde.c:222`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L222) `void HookFunctions()` -- Función para realizar el hooking de las funciones
- `DllMain` (function) [`modules/win_rootkit/mrhyde.c:272`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/mrhyde.c#L272) `BOOL APIENTRY DllMain(HMODULE hModule, DWORD ul_reason_for_call, LPVOID lpReserved)`

## modules/win_rootkit/win_rin3_rootkit.cs
- `SID.GetUsernameFromPid` (method) [`modules/win_rootkit/win_rin3_rootkit.cs:145`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_rin3_rootkit.cs#L145)
- `SID.ShouldHidePid` (method) [`modules/win_rootkit/win_rin3_rootkit.cs:203`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_rin3_rootkit.cs#L203)
- `SID.HookFindFirstFile` (method) [`modules/win_rootkit/win_rin3_rootkit.cs:214`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_rin3_rootkit.cs#L214)
- `SID.HookCreateFile` (method) [`modules/win_rootkit/win_rin3_rootkit.cs:226`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_rin3_rootkit.cs#L226)

## modules/win_rootkit/win_ring3_rootkit.c
- `DownloadDLL` (function) [`modules/win_rootkit/win_ring3_rootkit.c:79`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L79) `BOOL DownloadDLL(const char* url, PBYTE* buffer, DWORD* size)`
- `ReflectiveLoadDLL` (function) [`modules/win_rootkit/win_ring3_rootkit.c:99`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L99) `BOOL ReflectiveLoadDLL(PBYTE dllBuffer, DWORD dllSize)`
- `initPIDArray` (function) [`modules/win_rootkit/win_ring3_rootkit.c:146`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L146) `void initPIDArray(PIDArray *array)` -- Función para inicializar el arreglo de PIDs
- `addPID` (function) [`modules/win_rootkit/win_ring3_rootkit.c:153`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L153) `void addPID(PIDArray *array, DWORD pid)` -- Función para agregar un PID al arreglo
- `freePIDArray` (function) [`modules/win_rootkit/win_ring3_rootkit.c:162`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L162) `void freePIDArray(PIDArray *array)` -- Función para liberar la memoria del arreglo de PIDs
- `getPIDsFromTasklist` (function) [`modules/win_rootkit/win_ring3_rootkit.c:166`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L166) `void getPIDsFromTasklist(PIDArray *pidArray)`
- `AddDllToAppInitDLLs` (function) [`modules/win_rootkit/win_ring3_rootkit.c:191`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L191) `BOOL AddDllToAppInitDLLs(const char* dllPath)`
- `GetProcessIdByName` (function) [`modules/win_rootkit/win_ring3_rootkit.c:240`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L240) `DWORD GetProcessIdByName(const char* processName)`
- `Gifted` (function) [`modules/win_rootkit/win_ring3_rootkit.c:270`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L270) `BOOL Gifted(DWORD processId, const char* dllPath)`
- `elp` (function) [`modules/win_rootkit/win_ring3_rootkit.c:362`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L362) `void elp()`
- `ensure_pid_file_exists` (function) [`modules/win_rootkit/win_ring3_rootkit.c:382`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L382) `void ensure_pid_file_exists()`
- `ensure_key_file_exists` (function) [`modules/win_rootkit/win_ring3_rootkit.c:419`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L419) `void ensure_key_file_exists()`
- `ensure_hide_file_exists` (function) [`modules/win_rootkit/win_ring3_rootkit.c:446`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L446) `void ensure_hide_file_exists()`
- `giveGift` (function) [`modules/win_rootkit/win_ring3_rootkit.c:475`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L475) `BOOL giveGift()`
- `handle_client` (function) [`modules/win_rootkit/win_ring3_rootkit.c:526`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L526) `DWORD WINAPI handle_client(LPVOID client_socket)`
- `monitor_shell` (function) [`modules/win_rootkit/win_ring3_rootkit.c:755`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L755) `DWORD WINAPI monitor_shell(LPVOID data)`
- `main` (function) [`modules/win_rootkit/win_ring3_rootkit.c:865`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.c#L865) `int main()`

## modules/win_rootkit/win_ring3_rootkit.cpp
- `get_username_from_pid` (function) [`modules/win_rootkit/win_ring3_rootkit.cpp:42`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.cpp#L42) `char* get_username_from_pid(DWORD pid)`
- `should_hide_pid` (function) [`modules/win_rootkit/win_ring3_rootkit.cpp:65`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.cpp#L65) `int should_hide_pid(const char* pid)`
- `hook_FindFirstFile` (function) [`modules/win_rootkit/win_ring3_rootkit.cpp:75`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.cpp#L75) `HANDLE WINAPI hook_FindFirstFile(CONST char* path, WIN32_FIND_DATA* find_data)`
- `hook_CreateFile` (function) [`modules/win_rootkit/win_ring3_rootkit.cpp:85`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.cpp#L85) `HANDLE WINAPI hook_CreateFile(CONST char* path, DWORD access, DWORD share, LPSECURITY_ATTRIBUTES ...`
- `DllMain` (function) [`modules/win_rootkit/win_ring3_rootkit.cpp:94`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/win_rootkit/win_ring3_rootkit.cpp#L94) `BOOL APIENTRY DllMain(HMODULE hModule, DWORD ul_reason_for_call, LPVOID lpReserved)`

## modules/winbox_gym.py
Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/hardening.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/safe_exec.py), [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_exploit_bridge.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/chain_registry.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py)
Imported by: [`tests/test_handoff_agent_beacon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_handoff_agent_beacon.py)
- `load_index` (function) [`modules/winbox_gym.py:221`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L221) `def load_index(path)` -- Load the gym index, returning an empty mapping on failure.
- `vulnerabilities` (function) [`modules/winbox_gym.py:226`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L226) `def vulnerabilities(path)` -- Return every indexed lab vector.
- `get` (function) [`modules/winbox_gym.py:232`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L232) `def get(vuln_id, path)` -- Return one lab vector by id, or None.
- `chain_for` (function) [`modules/winbox_gym.py:241`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L241) `def chain_for(vuln_id, path)` -- Return the resolved chain for one lab vector, or None.
- `exploit_for` (function) [`modules/winbox_gym.py:251`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L251) `def exploit_for(vuln_id, path)` -- Return the exploit spec for one lab vector, or None.
- `validate_matrix` (function) [`modules/winbox_gym.py:261`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L261) `def validate_matrix(path)` -- Validate the index, exploit files and chains as one matrix.
- `summary` (function) [`modules/winbox_gym.py:311`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L311) `def summary(path)` -- Return counts by severity and service for operators.
- `binary_path` (function) [`modules/winbox_gym.py:361`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L361) `def binary_path()` -- Resolve a runnable winbox executable or None.
- `ensure_installed` (function) [`modules/winbox_gym.py:369`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L369) `def ensure_installed(params, timeout)` -- Clone and pip-install the upstream WinBox repo when the binary is missing.
- `check_readiness` (function) [`modules/winbox_gym.py:438`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L438) `def check_readiness(params)` -- Report WinBox lab readiness without installing anything.
- `ensure_prereqs` (function) [`modules/winbox_gym.py:479`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L479) `def ensure_prereqs(timeout)` -- Install missing lab host prerequisites through apt-get.
- `ensure_lab_ready` (function) [`modules/winbox_gym.py:846`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L846) `def ensure_lab_ready(params)` -- Bring the WinBox lab to attackable state in one idempotent call.
- `run_cli` (function) [`modules/winbox_gym.py:948`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L948) `def run_cli(args, timeout)` -- Run one allowlisted winbox CLI action without a shell.
- `vm_status` (function) [`modules/winbox_gym.py:1135`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L1135) `def vm_status(timeout)` -- Query the WinBox VM state and address.
- `vm_ip` (function) [`modules/winbox_gym.py:1169`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L1169) `def vm_ip()` -- Return the lab VM IPv4 address, or an empty string.
- `relay_ip` (function) [`modules/winbox_gym.py:1182`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L1182) `def relay_ip()` -- Return the attacker address the WinBox guest can route to.
- `resolve_target` (function) [`modules/winbox_gym.py:1214`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L1214) `def resolve_target()` -- Return the lab VM IP and mirror it into `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/payload.json)` rhost.
- `ensure_vm_running` (function) [`modules/winbox_gym.py:1228`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L1228) `def ensure_vm_running(timeout)` -- Start the lab VM when it is not running.
- `record_artifact` (function) [`modules/winbox_gym.py:1255`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L1255) `def record_artifact(name, output)` -- Persist one CLI transcript under ``sessions/winbox``.
- `attack_readiness` (function) [`modules/winbox_gym.py:1278`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L1278) `def attack_readiness(params)` -- Report whether the autonomous loop can attack the lab right now.
- `main` (function) [`modules/winbox_gym.py:1306`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/winbox_gym.py#L1306) `def main()` -- CLI: list | validate | summary | readiness.

## modules/wire_capture.py
Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/atomic_store.py)
Imported by: [`modules/loop/traffic.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/traffic.py)
- `WireStore.__init__` (method) [`modules/wire_capture.py:56`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/wire_capture.py#L56) `def __init__(self, task_id, base_dir)` -- Bind the store to a task, creating its directory lazily on write.
- `WireStore.directory` (method) [`modules/wire_capture.py:67`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/wire_capture.py#L67) `def directory(self)` -- Return the directory this store writes blobs into.
- `WireStore.has` (method) [`modules/wire_capture.py:82`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/wire_capture.py#L82) `def has(self, digest)` -- Return True when a raw blob for the digest already exists.
- `WireStore.capture` (method) [`modules/wire_capture.py:87`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/wire_capture.py#L87) `def capture(self, digest, raw, max_bytes)` -- Snapshot the full raw output for a digest, idempotently.
- `WireStore.truncated` (method) [`modules/wire_capture.py:129`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/wire_capture.py#L129) `def truncated(self, digest)` -- Return True when a captured blob was clipped below its full size.
- `WireStore.fetch` (method) [`modules/wire_capture.py:146`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/wire_capture.py#L146) `def fetch(self, digest)` -- Return the full raw output for a digest, or None when absent.

## modules/workspace.py
Imported by: [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_loop.py)
- `root` (function) [`modules/workspace.py:21`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/workspace.py#L21) `def root()` -- Return (and create) the workspace root directory.
- `resolve` (function) [`modules/workspace.py:27`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/workspace.py#L27) `def resolve(rel)` -- Resolve a workspace-relative path, refusing escapes.
- `list_entries` (function) [`modules/workspace.py:46`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/workspace.py#L46) `def list_entries(rel)` -- List one directory with names, kinds and sizes.
- `read_text` (function) [`modules/workspace.py:61`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/workspace.py#L61) `def read_text(rel, limit)` -- Read one file, truncated to the byte limit.
- `write_text` (function) [`modules/workspace.py:70`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/workspace.py#L70) `def write_text(rel, content)` -- Write one file, creating parents; returns the character count.
- `make_dir` (function) [`modules/workspace.py:81`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/workspace.py#L81) `def make_dir(rel)` -- Create one directory (parents included).
- `remove` (function) [`modules/workspace.py:88`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/workspace.py#L88) `def remove(rel)` -- Delete a file or directory tree inside the workspace.

## modules/world_graph.py
Depends on: [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/intel_fusion.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py)
Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2.py)
- `build_world_graph` (function) [`modules/world_graph.py:34`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_graph.py#L34) `def build_world_graph(sessions_dir, payload_path)` -- Build the world-model-only graph for the 3D explorer.

## modules/world_model.py
Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/enum.py), [`core/crypto.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/crypto.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/secrets.py), [`modules/cli_auth.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/cli_auth.py), [`modules/factsio.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/factsio.py)
Imported by: [`cli/commands/campaign.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/campaign.py), [`cli/commands/exploit.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/exploit.py), [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/help_ui.py), [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/mcp_bridge.py), [`cli/commands/netattack.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/netattack.py), [`cli/commands/privilege_escalation.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/privilege_escalation.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/pwn.py), [`cli/dashboard_tui.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/dashboard_tui.py), [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/ops_commands.py), [`cli/session_brief.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/session_brief.py), [`cli/session_resumer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/session_resumer.py), [`cli/status_bar.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/status_bar.py), [`cli/tips_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/tips_engine.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2.py), [`lazyc2/beacons/service.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/beacons/service.py), [`lazyc2/blueprints/orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/orchestrator.py), [`lazygui/services/backend.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazygui/services/backend.py), [`modules/atomic_exploit/session_manager.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_exploit/session_manager.py), [`modules/auto_nuclei.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/auto_nuclei.py), [`modules/beacon_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/beacon_loop.py), [`modules/beacon_recon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/beacon_recon.py), [`modules/bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/bloodhound_ingest.py), [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/daemon_selectors.py), [`modules/estorides_importer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/estorides_importer.py), [`modules/event_consumers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/event_consumers.py), [`modules/exploit_engine/profiling.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/exploit_engine/profiling.py), [`modules/exploit_recommender.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/exploit_recommender.py), [`modules/golden_path.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/golden_path.py), [`modules/gym_registry.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/gym_registry.py), [`modules/hash_cracker.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/hash_cracker.py), [`modules/integrations/nuclei_parser.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/nuclei_parser.py), [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/intel_fusion.py), [`modules/intelligence_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/intelligence_engine.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/killchain.py), [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_bridge.py), [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_exposure.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_handoff.py), [`modules/lazy_hostscore.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_hostscore.py), [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_intel.py), [`modules/lazy_osinfer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_osinfer.py), [`modules/lazy_surface_diff.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_surface_diff.py), [`modules/lazy_timeline.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_timeline.py), [`modules/lazy_world_diff.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_world_diff.py), [`modules/live_surface.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/live_surface.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py), [`modules/loop/worker_memory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/worker_memory.py), [`modules/loop_triggers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_triggers.py), [`modules/operation.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/operation.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/planner.py), [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/playbook_engine.py), [`modules/professional_report.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/professional_report.py), [`modules/selection/horuseye.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/horuseye.py), [`modules/session_index.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/session_index.py), [`modules/sinks/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/lazy_intel.py), [`modules/sinks/world_diff.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/world_diff.py), [`modules/sinks/world_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/world_model.py), [`modules/state_manager.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/state_manager.py), [`modules/surface_ops.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/surface_ops.py), [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/unified_dashboard.py), [`modules/verb_manifest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/verb_manifest.py), [`modules/world_graph.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_graph.py), [`skills/aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/aci_planner.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py), [`skills/mcp_tools/dashboard_snapshot.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/dashboard_snapshot.py), [`skills/mcp_tools/exploit_recommend.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/exploit_recommend.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/conftest.py), [`tests/test_beacon_first_checkin.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_beacon_first_checkin.py), [`tests/test_infra_disposable.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_infra_disposable.py), [`tests/test_killchain_snapshot.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_killchain_snapshot.py), [`tests/test_killchain_unified_v2.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_killchain_unified_v2.py), [`tests/test_loop_cli_catalog.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_cli_catalog.py), [`tests/test_loop_trigger_hints.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_loop_trigger_hints.py), [`tests/test_phase1_data_gaps.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_phase1_data_gaps.py), [`tests/test_world_model_extended.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_world_model_extended.py)
- `read_state_dict_status` (function) [`modules/world_model.py:363`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L363) `def read_state_dict_status(path)` -- Read state and report whether the on-disk document was authenticated.
- `read_state_dict` (function) [`modules/world_model.py:391`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L391) `def read_state_dict(path)` -- Read a world-model state dict, transparently decrypting at rest.
- `write_state_dict` (function) [`modules/world_model.py:413`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L413) `def write_state_dict(path, data)` -- Atomically write a world-model state dict encrypted at rest.
- `HostState.rank` (method) [`modules/world_model.py:473`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L473) `def rank(self)`
- `HostState.can_advance_to` (method) [`modules/world_model.py:476`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L476) `def can_advance_to(self, next_state)`
- `NetworkGraph.__init__` (method) [`modules/world_model.py:580`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L580) `def __init__(self)`
- `NetworkGraph.add_relation` (method) [`modules/world_model.py:587`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L587) `def add_relation(self, relation)` -- Add a directed edge.
- `NetworkGraph.neighbors` (method) [`modules/world_model.py:595`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L595) `def neighbors(self, node)` -- Return nodes reachable from *node* in one outbound hop.
- `NetworkGraph.in_degree` (method) [`modules/world_model.py:599`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L599) `def in_degree(self, node)` -- Count edges pointing INTO *node*.
- `NetworkGraph.out_degree` (method) [`modules/world_model.py:603`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L603) `def out_degree(self, node)` -- Count edges leaving *node*.
- `NetworkGraph.degree_centrality` (method) [`modules/world_model.py:607`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L607) `def degree_centrality(self)` -- Return (node, centrality_score) pairs sorted descending by score.
- `NetworkGraph.pivot_candidates` (method) [`modules/world_model.py:622`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L622) `def pivot_candidates(self, top_k)` -- Return the *top_k* highest-centrality nodes as pivot candidates.
- `NetworkGraph.to_dict` (method) [`modules/world_model.py:644`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L644) `def to_dict(self)`
- `NetworkGraph.from_dict` (method) [`modules/world_model.py:661`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L661) `def from_dict(cls, data)`
- `HostEntry.add_service` (method) [`modules/world_model.py:686`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L686) `def add_service(self, svc)`
- `HostEntry.advance` (method) [`modules/world_model.py:690`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L690) `def advance(self, new_state)` -- Advance state only if new_state is the next valid step.
- `HostEntry.to_dict` (method) [`modules/world_model.py:698`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L698) `def to_dict(self)`
- `HostEntry.from_dict` (method) [`modules/world_model.py:710`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L710) `def from_dict(cls, d)`
- `_PhaseDeriver.derive` (method) [`modules/world_model.py:747`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L747) `def derive(self, hosts)`
- `WorldModel.__init__` (method) [`modules/world_model.py:866`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L866) `def __init__(self, path)`
- `WorldModel.add_host` (method) [`modules/world_model.py:884`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L884) `def add_host(self, ip)`
- `WorldModel.reset_host` (method) [`modules/world_model.py:892`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L892) `def reset_host(self, ip)` -- Clear a single host's state back to UNSCANNED for a fresh scan.
- `WorldModel.remove_host` (method) [`modules/world_model.py:902`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L902) `def remove_host(self, ip)` -- Remove one host from the model and persist the change.
- `WorldModel.advance_host` (method) [`modules/world_model.py:918`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L918) `def advance_host(self, ip, new_state)`
- `WorldModel.add_service` (method) [`modules/world_model.py:927`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L927) `def add_service(self, ip, port, name, version, protocol)`
- `WorldModel.add_note` (method) [`modules/world_model.py:944`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L944) `def add_note(self, ip, note)`
- `WorldModel.set_os_hint` (method) [`modules/world_model.py:951`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L951) `def set_os_hint(self, ip, os_hint)` -- Set the operating system hint for a host.
- `WorldModel.get_host` (method) [`modules/world_model.py:965`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L965) `def get_host(self, ip)` -- Return a host entry by IP, or None if not found.
- `WorldModel.get_hosts_summary` (method) [`modules/world_model.py:977`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L977) `def get_hosts_summary(self)` -- Return a mapping of IP -> state for all tracked hosts.
- `WorldModel.add_credential` (method) [`modules/world_model.py:988`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L988) `def add_credential(self, value, host, service)`
- `WorldModel.link_credential_to_success` (method) [`modules/world_model.py:1020`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1020) `def link_credential_to_success(self, value, host)` -- Mark a credential as working for a specific host in the graph.
- `WorldModel.link_credential_to_failure` (method) [`modules/world_model.py:1041`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1041) `def link_credential_to_failure(self, value, host)` -- Mark a credential as rejected by a specific host in the graph.
- `WorldModel.add_vulnerability` (method) [`modules/world_model.py:1071`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1071) `def add_vulnerability(self, description, host, cve, severity)`
- `WorldModel.add_email` (method) [`modules/world_model.py:1077`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1077) `def add_email(self, address, host, context)`
- `WorldModel.add_domain` (method) [`modules/world_model.py:1083`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1083) `def add_domain(self, domain, host, context)`
- `WorldModel.update_from_findings` (method) [`modules/world_model.py:1097`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1097) `def update_from_findings(self, findings)` -- Integrate a list of Finding objects (from obs_parser.ObsParser).
- `WorldModel.consume_policy_facts` (method) [`modules/world_model.py:1170`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1170) `def consume_policy_facts(self, facts_path)` -- Ingest structured facts from FactStore's ``policy_facts.json``.
- `WorldModel.add_relation` (method) [`modules/world_model.py:1305`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1305) `def add_relation(self, source, target, relation, weight)` -- Add an arbitrary directed relationship to the network graph.
- `WorldModel.merge_relations` (method) [`modules/world_model.py:1326`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1326) `def merge_relations(self, relations)` -- Merge new graph relations in one persistence operation.
- `WorldModel.pivot_candidates` (method) [`modules/world_model.py:1357`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1357) `def pivot_candidates(self, top_k)` -- Return the top_k highest-centrality nodes as pivot candidates.
- `WorldModel.graph_snapshot` (method) [`modules/world_model.py:1365`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1365) `def graph_snapshot(self)` -- Return the full network graph as a serialisable dict.
- `WorldModel.get_phase` (method) [`modules/world_model.py:1372`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1372) `def get_phase(self)`
- `WorldModel.get_suggested_tools` (method) [`modules/world_model.py:1376`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1376) `def get_suggested_tools(self)`
- `WorldModel.to_context_string` (method) [`modules/world_model.py:1379`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1379) `def to_context_string(self)` -- Compact, LLM-readable summary of the current engagement state.
- `WorldModel.reload` (method) [`modules/world_model.py:1495`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1495) `def reload(self)` -- Discard in-memory state and re-read from the persisted file.
- `WorldModel.reset` (method) [`modules/world_model.py:1513`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1513) `def reset(self)` -- Clear all state and delete the persisted file.
- `WorldModel.snapshot` (method) [`modules/world_model.py:1527`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1527) `def snapshot(self)` -- Return a plain-dict snapshot (for JSON serialisation).
- `WorldModel.read_section` (method) [`modules/world_model.py:1543`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1543) `def read_section(self, key)` -- Return one allowlisted passthrough section.
- `WorldModel.write_section` (method) [`modules/world_model.py:1560`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1560) `def write_section(self, key, value)` -- Persist one allowlisted passthrough section atomically.
- `get_world_model` (function) [`modules/world_model.py:1588`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/world_model.py#L1588) `def get_world_model(path)` -- Return (or create) the module-level singleton WorldModel.

## modules/yaml_generator.py
Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py), [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ai_model.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/llm_factory.py)
- `YAMLPromptGenerator.__init__` (method) [`modules/yaml_generator.py:21`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yaml_generator.py#L21) `def __init__(self, provider, api_key)`
- `YAMLPromptGenerator.load_payload` (method) [`modules/yaml_generator.py:27`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yaml_generator.py#L27) `def load_payload(self)` -- Carga las variables desde payload.json (canonical loader).
- `YAMLPromptGenerator.generate_prompt` (method) [`modules/yaml_generator.py:55`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yaml_generator.py#L55) `def generate_prompt(self, user_request)` -- Genera el prompt para la IA en inglés
- `YAMLPromptGenerator.extract_yaml_from_markdown` (method) [`modules/yaml_generator.py:101`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yaml_generator.py#L101) `def extract_yaml_from_markdown(self, text)` -- Extrae el primer bloque YAML entre ```yaml y ```
- `YAMLPromptGenerator.create_yaml_addon` (method) [`modules/yaml_generator.py:110`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yaml_generator.py#L110) `def create_yaml_addon(self, user_request, output_dir)` -- Genera el YAML y lo guarda en disco
- `main` (function) [`modules/yaml_generator.py:142`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yaml_generator.py#L142) `def main()`

## modules/yara_scanner.py
Imported by: [`cli/commands/postexp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/postexp.py), [`modules/intelligence_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/intelligence_engine.py)
- `YaraScanner.__init__` (method) [`modules/yara_scanner.py:32`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yara_scanner.py#L32) `def __init__(self, rules_dir, auto_compile)`
- `YaraScanner.ensure_directory` (method) [`modules/yara_scanner.py:42`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yara_scanner.py#L42) `def ensure_directory(self)` -- Create the YARA rules directory if it does not exist.
- `YaraScanner.compile_all` (method) [`modules/yara_scanner.py:55`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yara_scanner.py#L55) `def compile_all(self)` -- Compile all .yar files in the rules directory.
- `YaraScanner.scan_file` (method) [`modules/yara_scanner.py:99`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yara_scanner.py#L99) `def scan_file(self, filepath, timeout)` -- Scan a single file with all compiled YARA rules.
- `target` (function) [`modules/yara_scanner.py:138`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yara_scanner.py#L138) `def target()`
- `YaraScanner.scan_directory` (method) [`modules/yara_scanner.py:188`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yara_scanner.py#L188) `def scan_directory(self, directory, recursive, extensions, max_files)` -- Scan all files in a directory recursively.
- `YaraScanner.add_rule` (method) [`modules/yara_scanner.py:259`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yara_scanner.py#L259) `def add_rule(self, name, content)` -- Add a new YARA rule to the rules directory.
- `YaraScanner.list_rules` (method) [`modules/yara_scanner.py:278`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yara_scanner.py#L278) `def list_rules(self)` -- List all YARA rules in the rules directory.
- `YaraScanner.download_community_rules` (method) [`modules/yara_scanner.py:301`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yara_scanner.py#L301) `def download_community_rules(self)` -- Attempt to download community YARA rules from popular repositories.
- `YaraScanner.ioc_scan` (method) [`modules/yara_scanner.py:331`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yara_scanner.py#L331) `def ioc_scan(self, target_path, iocs)` -- Scan for IOCs (hashes, strings, registry keys) in a file/directory.
- `create_default_rules` (function) [`modules/yara_scanner.py:374`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/yara_scanner.py#L374) `def create_default_rules()` -- Create a set of default YARA rules for common threats.

## plugins/generate_c_reverse_shell.lua
- `generate_c_reverse_shell` (function) [`plugins/generate_c_reverse_shell.lua:1`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_c_reverse_shell.lua#L1)
- `all` (function) [`plugins/generate_c_reverse_shell.lua:108`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_c_reverse_shell.lua#L108)

## plugins/generate_cleanup_commands.lua
- `generate_cleanup_commands` (function) [`plugins/generate_cleanup_commands.lua:3`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_cleanup_commands.lua#L3)

## plugins/generate_html_payload.lua
- `generate_html_payload` (function) [`plugins/generate_html_payload.lua:1`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_html_payload.lua#L1)

## plugins/generate_lateral_command.lua
- `generate_lateral_command` (function) [`plugins/generate_lateral_command.lua:4`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_lateral_command.lua#L4)

## plugins/generate_linux_asm_reverse_shell.lua
- `generate_linux_asm_reverse_shell` (function) [`plugins/generate_linux_asm_reverse_shell.lua:1`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_linux_asm_reverse_shell.lua#L1)
- `all` (function) [`plugins/generate_linux_asm_reverse_shell.lua:121`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_linux_asm_reverse_shell.lua#L121)

## plugins/generate_linux_raw_shellcode.lua
- `generate_linux_raw_shellcode` (function) [`plugins/generate_linux_raw_shellcode.lua:1`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_linux_raw_shellcode.lua#L1)

## plugins/generate_lolbird.lua
- `write_file` (function) [`plugins/generate_lolbird.lua:4`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_lolbird.lua#L4)
- `read_file` (function) [`plugins/generate_lolbird.lua:12`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_lolbird.lua#L12)
- `xor_hex_string` (function) [`plugins/generate_lolbird.lua:21`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_lolbird.lua#L21)
- `xor_string` (function) [`plugins/generate_lolbird.lua:31`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_lolbird.lua#L31)
- `generate_lolbird_ps1` (function) [`plugins/generate_lolbird.lua:44`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_lolbird.lua#L44)
- `Xor` (function) [`plugins/generate_lolbird.lua:64`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_lolbird.lua#L64)

## plugins/generate_msfvenom_loader.lua
- `execute_command_to_file` (function) [`plugins/generate_msfvenom_loader.lua:2`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_msfvenom_loader.lua#L2)
- `read_file` (function) [`plugins/generate_msfvenom_loader.lua:7`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_msfvenom_loader.lua#L7)
- `hex_to_nasm` (function) [`plugins/generate_msfvenom_loader.lua:18`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_msfvenom_loader.lua#L18)
- `generate_loader` (function) [`plugins/generate_msfvenom_loader.lua:49`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_msfvenom_loader.lua#L49)
- `generate_msfvenom_loader` (function) [`plugins/generate_msfvenom_loader.lua:104`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_msfvenom_loader.lua#L104)

## plugins/generate_msfvenom_loader_windows.lua
- `generate_msfvenom_loader_windows` (function) [`plugins/generate_msfvenom_loader_windows.lua:2`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_msfvenom_loader_windows.lua#L2)

## plugins/generate_reverse_shell.lua
- `generate_reverse_shell` (function) [`plugins/generate_reverse_shell.lua:1`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_reverse_shell.lua#L1)

## plugins/generate_stub.lua
- `write_file` (function) [`plugins/generate_stub.lua:4`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_stub.lua#L4)
- `read_file` (function) [`plugins/generate_stub.lua:12`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_stub.lua#L12)
- `xor_data` (function) [`plugins/generate_stub.lua:21`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_stub.lua#L21)
- `xor_string` (function) [`plugins/generate_stub.lua:30`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_stub.lua#L30)
- `generate_stub_ps1` (function) [`plugins/generate_stub.lua:43`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/generate_stub.lua#L43)

## plugins/init_plugins.lua
- `load_plugin` (function) [`plugins/init_plugins.lua:6`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/init_plugins.lua#L6)

## plugins/kerberos_harvest.lua
- `kerberos_harvest` (function) [`plugins/kerberos_harvest.lua:1`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/kerberos_harvest.lua#L1)

## plugins/lolbas_certutil_download_exec.lua
- `write_file` (function) [`plugins/lolbas_certutil_download_exec.lua:5`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/lolbas_certutil_download_exec.lua#L5)
- `read_file` (function) [`plugins/lolbas_certutil_download_exec.lua:13`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/lolbas_certutil_download_exec.lua#L13)
- `xor_data` (function) [`plugins/lolbas_certutil_download_exec.lua:21`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/lolbas_certutil_download_exec.lua#L21)

## plugins/lolbas_certutil_exe.lua
- `run_msfvenom` (function) [`plugins/lolbas_certutil_exe.lua:2`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/lolbas_certutil_exe.lua#L2)

## plugins/lolbas_wmic_xsl_execution.lua
- `write_file` (function) [`plugins/lolbas_wmic_xsl_execution.lua:4`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/lolbas_wmic_xsl_execution.lua#L4)

## plugins/parse_nmap_with_xmlstarlet.lua
- `parse_nmap_with_xmlstarlet` (function) [`plugins/parse_nmap_with_xmlstarlet.lua:1`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/parse_nmap_with_xmlstarlet.lua#L1)

## plugins/validate_shellcode.lua
- `hex_to_bytes` (function) [`plugins/validate_shellcode.lua:2`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/validate_shellcode.lua#L2)
- `esc_hex_to_bytes` (function) [`plugins/validate_shellcode.lua:21`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/validate_shellcode.lua#L21)
- `hex_list_to_byte_values` (function) [`plugins/validate_shellcode.lua:65`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/validate_shellcode.lua#L65)
- `validate_shellcode` (function) [`plugins/validate_shellcode.lua:81`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/validate_shellcode.lua#L81)

## plugins/visualize_network.lua
- `visualize_network` (function) [`plugins/visualize_network.lua:1`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/plugins/visualize_network.lua#L1)

## poc_tui/app.py
Depends on: [`cli/commands/containers.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/containers.py), [`core/text.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/text.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyown.py)
Imported by: [`poc_tui/__main__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/__main__.py), [`poc_tui/test_app.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/test_app.py)
- `ShellBackend.__init__` (method) [`poc_tui/app.py:47`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L47) `def __init__(self, base_dir)`
- `ShellBackend.import_shell_class` (method) [`poc_tui/app.py:53`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L53) `def import_shell_class(self)` -- Import LazyOwnShell in the main thread (required for signal handlers).
- `ShellBackend.start` (method) [`poc_tui/app.py:71`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L71) `def start(self)` -- Instantiate LazyOwnShell (must be called from main thread).
- `ShellBackend.run` (method) [`poc_tui/app.py:83`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L83) `def run(self, cmd)` -- Execute a command and return its captured output.
- `ShellBackend.get_commands` (method) [`poc_tui/app.py:106`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L106) `def get_commands(self)` -- Return {command_name: help_text} from the live shell.
- `ShellBackend.get_aliases` (method) [`poc_tui/app.py:119`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L119) `def get_aliases(self)`
- `ShellBackend.stop` (method) [`poc_tui/app.py:124`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L124) `def stop(self)`
- `DashboardPanel.__init__` (method) [`poc_tui/app.py:140`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L140) `def __init__(self, base_dir)`
- `DashboardPanel.compose` (method) [`poc_tui/app.py:144`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L144) `def compose(self)`
- `DashboardPanel.refresh_data` (method) [`poc_tui/app.py:165`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L165) `def refresh_data(self, backend, cmd_count)` -- Pull latest state from the LIVE shell params (not stale disk file).
- `PluginBrowser.__init__` (method) [`poc_tui/app.py:198`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L198) `def __init__(self)`
- `PluginBrowser.compose` (method) [`poc_tui/app.py:201`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L201) `def compose(self)`
- `PluginBrowser.update_commands` (method) [`poc_tui/app.py:207`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L207) `def update_commands(self, commands)`
- `OutputPanel.__init__` (method) [`poc_tui/app.py:248`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L248) `def __init__(self)`
- `OutputPanel.compose` (method) [`poc_tui/app.py:252`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L252) `def compose(self)`
- `OutputPanel.write_renderable` (method) [`poc_tui/app.py:258`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L258) `def write_renderable(self, renderable)` -- Write a Rich renderable (no markup parsing applied).
- `OutputPanel.write_markup` (method) [`poc_tui/app.py:263`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L263) `def write_markup(self, text)` -- Write a trusted internal string with Rich markup.
- `OutputPanel.append_command` (method) [`poc_tui/app.py:268`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L268) `def append_command(self, cmd)`
- `OutputPanel.append_result` (method) [`poc_tui/app.py:273`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L273) `def append_result(self, text, success)` -- Write real shell output, converting ANSI — never markup-parsed.
- `OutputPanel.append_error` (method) [`poc_tui/app.py:283`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L283) `def append_error(self, text)` -- Write a TUI-side error message (plain, no markup from unsafe text).
- `OutputPanel.append_system` (method) [`poc_tui/app.py:287`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L287) `def append_system(self, text)` -- Write a TUI-side status message.
- `LazyOwnTUI.__init__` (method) [`poc_tui/app.py:394`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L394) `def __init__(self, base_dir)`
- `LazyOwnTUI.compose` (method) [`poc_tui/app.py:405`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L405) `def compose(self)`
- `LazyOwnTUI.on_mount` (method) [`poc_tui/app.py:418`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L418) `def on_mount(self)` -- Start the real cmd2 shell backend.
- `LazyOwnTUI.execute_command` (method) [`poc_tui/app.py:470`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L470) `def execute_command(self, cmd_str)` -- Send command to real cmd2 shell, display captured output.
- `LazyOwnTUI.action_clear_output` (method) [`poc_tui/app.py:539`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L539) `def action_clear_output(self)`
- `LazyOwnTUI.action_tab_complete` (method) [`poc_tui/app.py:544`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L544) `def action_tab_complete(self)`
- `LazyOwnTUI.action_toggle_sidebar` (method) [`poc_tui/app.py:549`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L549) `def action_toggle_sidebar(self)`
- `LazyOwnTUI.action_refresh_dashboard` (method) [`poc_tui/app.py:555`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L555) `def action_refresh_dashboard(self)`
- `LazyOwnTUI.action_quit` (method) [`poc_tui/app.py:561`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L561) `def action_quit(self)` -- Clean shutdown: drop the queue, stop the shell, exit the app.
- `LazyOwnTUI.on_command_submitted` (method) [`poc_tui/app.py:577`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L577) `def on_command_submitted(self, event)`
- `LazyOwnTUI.on_key` (method) [`poc_tui/app.py:586`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L586) `def on_key(self, event)`
- `main` (function) [`poc_tui/app.py:629`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/app.py#L629) `def main()`

## poc_tui/config.py
Imported by: [`poc_tui/plugin_loader.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/plugin_loader.py)
- `PayloadConfig.reload` (method) [`poc_tui/config.py:21`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/config.py#L21) `def reload(self)` -- Re-read payload.json from disk.
- `PayloadConfig.save` (method) [`poc_tui/config.py:28`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/config.py#L28) `def save(self)` -- Persist current state back to payload.json.
- `PayloadConfig.get` (method) [`poc_tui/config.py:35`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/config.py#L35) `def get(self, key, default)`
- `PayloadConfig.set` (method) [`poc_tui/config.py:38`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/config.py#L38) `def set(self, key, value)`
- `PayloadConfig.keys` (method) [`poc_tui/config.py:41`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/config.py#L41) `def keys(self)`
- `PayloadConfig.items` (method) [`poc_tui/config.py:44`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/config.py#L44) `def items(self)`

## poc_tui/plugin_loader.py
Depends on: [`core/addon_args.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/addon_args.py), [`poc_tui/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/config.py)
- `PluginLoader.__init__` (method) [`poc_tui/plugin_loader.py:85`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/plugin_loader.py#L85) `def __init__(self, config, base_dir)`
- `wrapper` (function) [`poc_tui/plugin_loader.py:111`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/plugin_loader.py#L111) `def wrapper(arg)`
- `PluginLoader.load_all` (method) [`poc_tui/plugin_loader.py:133`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/plugin_loader.py#L133) `def load_all(self)` -- Load yaml addons, lua plugins, and .tool files.
- `wrapper` (function) [`poc_tui/plugin_loader.py:166`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/plugin_loader.py#L166) `def wrapper(arg)`
- `wrapper` (function) [`poc_tui/plugin_loader.py:263`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/plugin_loader.py#L263) `def wrapper(arg)`
- `_LuaAppProxy.__init__` (method) [`poc_tui/plugin_loader.py:288`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/plugin_loader.py#L288) `def __init__(self, config)`
- `_LuaAppProxy.params` (method) [`poc_tui/plugin_loader.py:292`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/plugin_loader.py#L292) `def params(self)`
- `_LuaAppProxy.one_cmd` (method) [`poc_tui/plugin_loader.py:295`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/poc_tui/plugin_loader.py#L295) `def one_cmd(self, cmd)`

## scripts/addon_migration_audit.py
- `audit_module` (function) [`scripts/addon_migration_audit.py:361`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/addon_migration_audit.py#L361) `def audit_module(path, shared_categories)` -- Classify every ``do_*`` command defined in one commands module.
- `build_ledger` (function) [`scripts/addon_migration_audit.py:409`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/addon_migration_audit.py#L409) `def build_ledger()` -- Audit every commands module and return the full ledger payload.
- `main` (function) [`scripts/addon_migration_audit.py:429`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/addon_migration_audit.py#L429) `def main()` -- Build the ledger, write it to ``sessions/`` and print a summary.

## scripts/backfill_addon_os_trigger.py
- `classify_os` (function) [`scripts/backfill_addon_os_trigger.py:104`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/backfill_addon_os_trigger.py#L104) `def classify_os(filename)` -- Return a MITRE-platform string for the addon based on filename.
- `known_trigger` (function) [`scripts/backfill_addon_os_trigger.py:121`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/backfill_addon_os_trigger.py#L121) `def known_trigger(name)` -- Return the curated trigger tuple for an addon, or ``()``.
- `render_trigger` (function) [`scripts/backfill_addon_os_trigger.py:127`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/backfill_addon_os_trigger.py#L127) `def render_trigger(trigger)` -- Render the trigger field as inline YAML matching the project style.
- `patch` (function) [`scripts/backfill_addon_os_trigger.py:141`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/backfill_addon_os_trigger.py#L141) `def patch(path)` -- Return the new file content with ``os`` and ``trigger`` inserted.
- `main` (function) [`scripts/backfill_addon_os_trigger.py:175`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/backfill_addon_os_trigger.py#L175) `def main()` -- Walk every addon and rewrite files that need backfilling.

## scripts/broadcom_wps_drive.sh
- `log` (function) [`scripts/broadcom_wps_drive.sh:53`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L53)
- `warn` (function) [`scripts/broadcom_wps_drive.sh:54`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L54)
- `die` (function) [`scripts/broadcom_wps_drive.sh:55`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L55)
- `usage` (function) [`scripts/broadcom_wps_drive.sh:57`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L57)
- `payload_value` (function) [`scripts/broadcom_wps_drive.sh:61`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L61)
- `parse_flags` (function) [`scripts/broadcom_wps_drive.sh:81`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L81)
- `detect_interface` (function) [`scripts/broadcom_wps_drive.sh:151`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L151)
- `is_wireless` (function) [`scripts/broadcom_wps_drive.sh:162`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L162)
- `apply_interface` (function) [`scripts/broadcom_wps_drive.sh:166`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L166)
- `resolve_interface` (function) [`scripts/broadcom_wps_drive.sh:170`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L170)
- `is_root` (function) [`scripts/broadcom_wps_drive.sh:190`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L190)
- `have_sudo` (function) [`scripts/broadcom_wps_drive.sh:194`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L194)
- `elevate` (function) [`scripts/broadcom_wps_drive.sh:200`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L200)
- `interface_mode` (function) [`scripts/broadcom_wps_drive.sh:210`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L210)
- `interface_up` (function) [`scripts/broadcom_wps_drive.sh:216`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L216)
- `python_bin` (function) [`scripts/broadcom_wps_drive.sh:227`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L227)
- `has_scapy` (function) [`scripts/broadcom_wps_drive.sh:231`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L231)
- `do_monitor` (function) [`scripts/broadcom_wps_drive.sh:235`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L235)
- `do_unmonitor` (function) [`scripts/broadcom_wps_drive.sh:247`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L247)
- `ensure_monitor_mode` (function) [`scripts/broadcom_wps_drive.sh:259`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L259)
- `run_fingerprint` (function) [`scripts/broadcom_wps_drive.sh:268`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L268)
- `run_yara` (function) [`scripts/broadcom_wps_drive.sh:308`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L308)
- `do_status` (function) [`scripts/broadcom_wps_drive.sh:325`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L325)
- `do_doctor` (function) [`scripts/broadcom_wps_drive.sh:348`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L348)
- `main` (function) [`scripts/broadcom_wps_drive.sh:404`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/broadcom_wps_drive.sh#L404)

## scripts/check_claims.py
Depends on: [`core/claims.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/claims.py)
- `main` (function) [`scripts/check_claims.py:25`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_claims.py#L25) `def main(argv)` -- Run the lint and return the process exit code.

## scripts/check_contract_manifest.py
Imported by: [`tests/test_contract_manifest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_contract_manifest.py)
- `check_manifest` (function) [`scripts/check_contract_manifest.py:176`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_contract_manifest.py#L176) `def check_manifest(config)` -- Return the list of documented contracts that are missing on disk.
- `main` (function) [`scripts/check_contract_manifest.py:229`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_contract_manifest.py#L229) `def main(argv)` -- Run the manifest check and return the process exit code.

## scripts/check_dead_code.py
- `iter_py_files` (function) [`scripts/check_dead_code.py:100`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_dead_code.py#L100) `def iter_py_files()`
- `iter_surface_files` (function) [`scripts/check_dead_code.py:104`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_dead_code.py#L104) `def iter_surface_files()`
- `is_registered` (function) [`scripts/check_dead_code.py:111`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_dead_code.py#L111) `def is_registered(node)`
- `is_dynamic` (function) [`scripts/check_dead_code.py:129`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_dead_code.py#L129) `def is_dynamic(name)`
- `collect_candidates` (function) [`scripts/check_dead_code.py:133`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_dead_code.py#L133) `def collect_candidates(tree, rel)`
- `visit_body` (function) [`scripts/check_dead_code.py:136`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_dead_code.py#L136) `def visit_body(body, class_name)`
- `collect_identifiers` (function) [`scripts/check_dead_code.py:151`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_dead_code.py#L151) `def collect_identifiers(tree)`
- `main` (function) [`scripts/check_dead_code.py:161`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_dead_code.py#L161) `def main()`

## scripts/check_freeze.py
- `main` (function) [`scripts/check_freeze.py:52`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/check_freeze.py#L52) `def main()` -- Run the freeze gate.

## scripts/devtools/command_audit.py
Depends on: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyown.py)
- `argparser_commands` (function) [`scripts/devtools/command_audit.py:40`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/devtools/command_audit.py#L40) `def argparser_commands(config)` -- Return the command names decorated with ``@with_argparser``.
- `audit` (function) [`scripts/devtools/command_audit.py:65`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/devtools/command_audit.py#L65) `def audit(config)` -- Run the dispatch and parser audit.
- `main` (function) [`scripts/devtools/command_audit.py:105`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/devtools/command_audit.py#L105) `def main(argv)` -- Run the audit and return the process exit code.

## scripts/devtools/core_smoke.py
Depends on: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/hardening.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/payload_schema.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/db.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/killchain.py), [`modules/payload_factory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/payload_factory.py)
- `check_surfaces` (function) [`scripts/devtools/core_smoke.py:64`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/devtools/core_smoke.py#L64) `def check_surfaces(config)` -- Return the dotted names that are missing from the imported modules.
- `check_calls` (function) [`scripts/devtools/core_smoke.py:81`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/devtools/core_smoke.py#L81) `def check_calls()` -- Exercise a small safe subset of the public API.
- `main` (function) [`scripts/devtools/core_smoke.py:118`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/devtools/core_smoke.py#L118) `def main()` -- Run the smoke check and return the process exit code.

## scripts/dirtyinit_drive.sh
- `log` (function) [`scripts/dirtyinit_drive.sh:65`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L65)
- `warn` (function) [`scripts/dirtyinit_drive.sh:66`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L66)
- `die` (function) [`scripts/dirtyinit_drive.sh:67`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L67)
- `payload_value` (function) [`scripts/dirtyinit_drive.sh:69`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L69)
- `parse_flags` (function) [`scripts/dirtyinit_drive.sh:89`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L89)
- `require_adb` (function) [`scripts/dirtyinit_drive.sh:130`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L130)
- `require_device` (function) [`scripts/dirtyinit_drive.sh:134`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L134)
- `find_sdk` (function) [`scripts/dirtyinit_drive.sh:141`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L141)
- `find_ndk` (function) [`scripts/dirtyinit_drive.sh:152`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L152)
- `find_build_tools` (function) [`scripts/dirtyinit_drive.sh:166`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L166)
- `find_android_jar` (function) [`scripts/dirtyinit_drive.sh:173`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L173)
- `find_ndk_clang` (function) [`scripts/dirtyinit_drive.sh:185`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L185)
- `find_java_tool` (function) [`scripts/dirtyinit_drive.sh:201`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L201)
- `pack_apk` (function) [`scripts/dirtyinit_drive.sh:211`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L211)
- `compile_activity` (function) [`scripts/dirtyinit_drive.sh:255`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L255)
- `do_build` (function) [`scripts/dirtyinit_drive.sh:265`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L265)
- `do_install` (function) [`scripts/dirtyinit_drive.sh:329`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L329)
- `do_launch` (function) [`scripts/dirtyinit_drive.sh:340`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L340)
- `tap_button` (function) [`scripts/dirtyinit_drive.sh:348`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L348)
- `do_auto` (function) [`scripts/dirtyinit_drive.sh:382`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L382)
- `do_extract` (function) [`scripts/dirtyinit_drive.sh:393`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L393)
- `do_stage` (function) [`scripts/dirtyinit_drive.sh:402`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L402)
- `do_run` (function) [`scripts/dirtyinit_drive.sh:412`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L412)
- `do_logs` (function) [`scripts/dirtyinit_drive.sh:418`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L418)
- `do_status` (function) [`scripts/dirtyinit_drive.sh:423`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L423)
- `do_doctor` (function) [`scripts/dirtyinit_drive.sh:468`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L468)
- `do_help` (function) [`scripts/dirtyinit_drive.sh:525`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L525)
- `main` (function) [`scripts/dirtyinit_drive.sh:529`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dirtyinit_drive.sh#L529)

## scripts/dispatch_sweep.py
Depends on: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyown.py), [`modules/command_executor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/command_executor.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py)
- `_FakeResult.__init__` (method) [`scripts/dispatch_sweep.py:51`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L51) `def __init__(self)`
- `_FakeResult.communicate` (method) [`scripts/dispatch_sweep.py:59`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L59) `def communicate(input, timeout)`
- `_FakeResult.poll` (method) [`scripts/dispatch_sweep.py:68`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L68) `def poll(self)`
- `_FakeResult.wait` (method) [`scripts/dispatch_sweep.py:71`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L71) `def wait(self, timeout)`
- `_FakeResult.kill` (method) [`scripts/dispatch_sweep.py:74`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L74) `def kill(self)`
- `_StubExecutor.__init__` (method) [`scripts/dispatch_sweep.py:79`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L79) `def __init__(self)`
- `_StubExecutor.run` (method) [`scripts/dispatch_sweep.py:82`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L82) `def run(self, command, env)`
- `_StubExecutor.run_passthrough` (method) [`scripts/dispatch_sweep.py:86`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L86) `def run_passthrough(self, command, env)`
- `_StubExecutor.run_tee` (method) [`scripts/dispatch_sweep.py:90`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L90) `def run_tee(self, command, env)`
- `_StubExecutor.set_thread_timeout` (method) [`scripts/dispatch_sweep.py:94`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L94) `def set_thread_timeout(self)`
- `_StubExecutor.clear_thread_timeout` (method) [`scripts/dispatch_sweep.py:97`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L97) `def clear_thread_timeout(self)`
- `_StubExecutor.set_thread_stdin_devnull` (method) [`scripts/dispatch_sweep.py:100`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L100) `def set_thread_stdin_devnull(self)`
- `_StubExecutor.clear_thread_stdin_devnull` (method) [`scripts/dispatch_sweep.py:103`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L103) `def clear_thread_stdin_devnull(self)`
- `_StubExecutor.shutdown` (method) [`scripts/dispatch_sweep.py:106`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L106) `def shutdown(self)`
- `_StubExecutor.last_exit_code` (method) [`scripts/dispatch_sweep.py:109`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L109) `def last_exit_code(self)`
- `_FakeResponse.json` (method) [`scripts/dispatch_sweep.py:202`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L202) `def json()`
- `_FakeResponse.iter_content` (method) [`scripts/dispatch_sweep.py:205`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L205) `def iter_content(self)`
- `_FakeResponse.raise_for_status` (method) [`scripts/dispatch_sweep.py:209`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L209) `def raise_for_status()`
- `sweep` (function) [`scripts/dispatch_sweep.py:348`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L348) `def sweep(start, limit, stride, isolated)` -- Dispatch every indexed command once and classify the outcome.
- `main` (function) [`scripts/dispatch_sweep.py:435`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/dispatch_sweep.py#L435) `def main()` -- Run the sweep and exit 1 when any dispatch crashed.

## scripts/generate_sbom.py
- `parse_requirement` (function) [`scripts/generate_sbom.py:25`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/generate_sbom.py#L25) `def parse_requirement(line)` -- Split one requirements line into (name, pinned_version|None).
- `collect_components` (function) [`scripts/generate_sbom.py:37`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/generate_sbom.py#L37) `def collect_components(with_ml)` -- Parse requirements files into CycloneDX components, deduplicated.
- `project_version` (function) [`scripts/generate_sbom.py:68`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/generate_sbom.py#L68) `def project_version()` -- Read the package version from pyproject.toml.
- `build_sbom` (function) [`scripts/generate_sbom.py:74`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/generate_sbom.py#L74) `def build_sbom(with_ml)` -- Assemble the CycloneDX document.
- `main` (function) [`scripts/generate_sbom.py:92`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/generate_sbom.py#L92) `def main()` -- CLI entry point.

## scripts/journal.py
- `JournalConfig.from_git_remote` (method) [`scripts/journal.py:71`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/journal.py#L71) `def from_git_remote(cls, remote, category)` -- Build a config from the ``origin`` remote of the current checkout.
- `Journal.repo_id` (method) [`scripts/journal.py:184`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/journal.py#L184) `def repo_id(self)` -- The GraphQL node id of the repository.
- `Journal.category_id` (method) [`scripts/journal.py:192`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/journal.py#L192) `def category_id(self)` -- The GraphQL node id of the journal category.
- `Journal.post` (method) [`scripts/journal.py:206`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/journal.py#L206) `def post(self, title, body)` -- Create a journal entry and return its number, url, and title.
- `Journal.entries` (method) [`scripts/journal.py:223`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/journal.py#L223) `def entries(self, limit)` -- Return the most recently updated journal entries.
- `main` (function) [`scripts/journal.py:264`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/journal.py#L264) `def main(argv)` -- Run the journal CLI and return the process exit code.

## scripts/key.py
Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/console.py), [`core/prompt.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/prompt.py)
- `main` (function) [`scripts/key.py:10`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/key.py#L10) `def main()`

## scripts/lazy_llamacpp_serve.sh
- `healthy` (function) [`scripts/lazy_llamacpp_serve.sh:33`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/lazy_llamacpp_serve.sh#L33)

## scripts/lazy_llamacpp_setup.sh
- `ask` (function) [`scripts/lazy_llamacpp_setup.sh:40`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/lazy_llamacpp_setup.sh#L40)

## scripts/lazy_opencode_config.py
Imported by: [`skills/mcp_tools/opencode_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/opencode_config.py)
- `patch_opencode` (function) [`scripts/lazy_opencode_config.py:46`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/lazy_opencode_config.py#L46) `def patch_opencode(set_default, host)` -- Merge the llamacpp provider into the opencode config.
- `patch_hermes` (function) [`scripts/lazy_opencode_config.py:93`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/lazy_opencode_config.py#L93) `def patch_hermes(host)` -- Point the hermes config at the local llama.cpp server.
- `main` (function) [`scripts/lazy_opencode_config.py:150`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/lazy_opencode_config.py#L150) `def main(argv)` -- CLI entry: ``--target opencode|hermes|both [--set-default]``.

## scripts/mcp_call.py
- `_ToolAnswer.__init__` (method) [`scripts/mcp_call.py:46`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/mcp_call.py#L46) `def __init__(self, text, is_error)`
- `main` (function) [`scripts/mcp_call.py:173`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/mcp_call.py#L173) `def main(argv)` -- Parse the CLI, execute one MCP tool and print its answer.

## scripts/mutate.sh
- `runners` (function) [`scripts/mutate.sh:29`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/mutate.sh#L29)
- `changed_sources` (function) [`scripts/mutate.sh:33`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/mutate.sh#L33)
- `usage` (function) [`scripts/mutate.sh:40`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/mutate.sh#L40)

## scripts/mutation_gate.py
- `discover_runners` (function) [`scripts/mutation_gate.py:25`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/mutation_gate.py#L25) `def discover_runners()` -- Return sorted curated mutation runners.
- `run_runner` (function) [`scripts/mutation_gate.py:34`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/mutation_gate.py#L34) `def run_runner(path, timeout_s)` -- Execute one mutation runner.
- `main` (function) [`scripts/mutation_gate.py:63`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/mutation_gate.py#L63) `def main(argv)` -- Entry point for the mutation gate.


Next: [API_p24.md](Agent-API_p24)
