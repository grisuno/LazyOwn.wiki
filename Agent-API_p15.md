# API (page 15 of 20)
Previous: [API_p14.md](Agent-API_p14)

## modules/win_rootkit/backup.c
- `elp` (function) [`modules/win_rootkit/backup.c:66`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/backup.c#L66) `void elp()`
- `ensure_pid_file_exists` (function) [`modules/win_rootkit/backup.c:86`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/backup.c#L86) `void ensure_pid_file_exists()`
- `ensure_key_file_exists` (function) [`modules/win_rootkit/backup.c:123`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/backup.c#L123) `void ensure_key_file_exists()`
- `ensure_hide_file_exists` (function) [`modules/win_rootkit/backup.c:150`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/backup.c#L150) `void ensure_hide_file_exists()`
- `infect_command` (function) [`modules/win_rootkit/backup.c:179`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/backup.c#L179) `void infect_command()`
- `handle_client` (function) [`modules/win_rootkit/backup.c:204`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/backup.c#L204) `DWORD WINAPI handle_client(LPVOID client_socket)`
- `monitor_shell` (function) [`modules/win_rootkit/backup.c:430`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/backup.c#L430) `DWORD WINAPI monitor_shell(LPVOID data)`
- `main` (function) [`modules/win_rootkit/backup.c:540`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/backup.c#L540) `int main()`

## modules/win_rootkit/mrhyde.c
- `RunExperiment` (function) [`modules/win_rootkit/mrhyde.c:19`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L19) `void __cdecl RunExperiment()` -- Define the RunExperiment function
- `load_hidden_pids` (function) [`modules/win_rootkit/mrhyde.c:24`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L24) `void load_hidden_pids()`
- `load_hidden_files` (function) [`modules/win_rootkit/mrhyde.c:47`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L47) `void load_hidden_files()`
- `FindProcessId` (function) [`modules/win_rootkit/mrhyde.c:89`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L89) `DWORD FindProcessId(const char* processName)`
- `HideProcessByPID` (function) [`modules/win_rootkit/mrhyde.c:115`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L115) `void HideProcessByPID(DWORD pid)`
- `search_pid` (function) [`modules/win_rootkit/mrhyde.c:137`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L137) `BOOL search_pid()`
- `should_hide_pid` (function) [`modules/win_rootkit/mrhyde.c:147`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L147) `BOOL should_hide_pid(DWORD pid)`
- `should_hide_file` (function) [`modules/win_rootkit/mrhyde.c:161`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L161) `BOOL should_hide_file(const char* filename)`
- `HookedFindFirstFile` (function) [`modules/win_rootkit/mrhyde.c:171`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L171) `HANDLE WINAPI HookedFindFirstFile(LPCSTR lpFileName, LPWIN32_FIND_DATA lpFindFileData)` -- Hook para FindFirstFile
- `HookedFindNextFile` (function) [`modules/win_rootkit/mrhyde.c:180`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L180) `BOOL WINAPI HookedFindNextFile(HANDLE hFindFile, LPWIN32_FIND_DATA lpFindFileData)` -- Hook para FindNextFile
- `HookedCreateToolhelp32Snapshot` (function) [`modules/win_rootkit/mrhyde.c:189`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L189) `HANDLE WINAPI HookedCreateToolhelp32Snapshot(DWORD dwFlags, DWORD th32ProcessID)` -- Hook para CreateToolhelp32Snapshot
- `HookedProcess32First` (function) [`modules/win_rootkit/mrhyde.c:198`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L198) `BOOL WINAPI HookedProcess32First(HANDLE hSnapshot, LPPROCESSENTRY32 lppe)` -- Hook para Process32First
- `HookedProcess32Next` (function) [`modules/win_rootkit/mrhyde.c:210`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L210) `BOOL WINAPI HookedProcess32Next(HANDLE hSnapshot, LPPROCESSENTRY32 lppe)` -- Hook para Process32Next
- `HookFunctions` (function) [`modules/win_rootkit/mrhyde.c:222`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L222) `void HookFunctions()` -- Función para realizar el hooking de las funciones
- `DllMain` (function) [`modules/win_rootkit/mrhyde.c:272`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/mrhyde.c#L272) `BOOL APIENTRY DllMain(HMODULE hModule, DWORD ul_reason_for_call, LPVOID lpReserved)`

## modules/win_rootkit/win_rin3_rootkit.cs
- `SID.GetUsernameFromPid` (method) [`modules/win_rootkit/win_rin3_rootkit.cs:143`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_rin3_rootkit.cs#L143)
- `SID.ShouldHidePid` (method) [`modules/win_rootkit/win_rin3_rootkit.cs:201`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_rin3_rootkit.cs#L201)
- `SID.HookFindFirstFile` (method) [`modules/win_rootkit/win_rin3_rootkit.cs:212`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_rin3_rootkit.cs#L212)
- `SID.HookCreateFile` (method) [`modules/win_rootkit/win_rin3_rootkit.cs:224`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_rin3_rootkit.cs#L224)

## modules/win_rootkit/win_ring3_rootkit.c
- `DownloadDLL` (function) [`modules/win_rootkit/win_ring3_rootkit.c:79`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L79) `BOOL DownloadDLL(const char* url, PBYTE* buffer, DWORD* size)`
- `ReflectiveLoadDLL` (function) [`modules/win_rootkit/win_ring3_rootkit.c:99`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L99) `BOOL ReflectiveLoadDLL(PBYTE dllBuffer, DWORD dllSize)`
- `initPIDArray` (function) [`modules/win_rootkit/win_ring3_rootkit.c:146`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L146) `void initPIDArray(PIDArray *array)` -- Función para inicializar el arreglo de PIDs
- `addPID` (function) [`modules/win_rootkit/win_ring3_rootkit.c:153`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L153) `void addPID(PIDArray *array, DWORD pid)` -- Función para agregar un PID al arreglo
- `freePIDArray` (function) [`modules/win_rootkit/win_ring3_rootkit.c:162`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L162) `void freePIDArray(PIDArray *array)` -- Función para liberar la memoria del arreglo de PIDs
- `getPIDsFromTasklist` (function) [`modules/win_rootkit/win_ring3_rootkit.c:166`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L166) `void getPIDsFromTasklist(PIDArray *pidArray)`
- `AddDllToAppInitDLLs` (function) [`modules/win_rootkit/win_ring3_rootkit.c:191`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L191) `BOOL AddDllToAppInitDLLs(const char* dllPath)`
- `GetProcessIdByName` (function) [`modules/win_rootkit/win_ring3_rootkit.c:240`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L240) `DWORD GetProcessIdByName(const char* processName)`
- `Gifted` (function) [`modules/win_rootkit/win_ring3_rootkit.c:270`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L270) `BOOL Gifted(DWORD processId, const char* dllPath)`
- `elp` (function) [`modules/win_rootkit/win_ring3_rootkit.c:362`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L362) `void elp()`
- `ensure_pid_file_exists` (function) [`modules/win_rootkit/win_ring3_rootkit.c:382`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L382) `void ensure_pid_file_exists()`
- `ensure_key_file_exists` (function) [`modules/win_rootkit/win_ring3_rootkit.c:419`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L419) `void ensure_key_file_exists()`
- `ensure_hide_file_exists` (function) [`modules/win_rootkit/win_ring3_rootkit.c:446`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L446) `void ensure_hide_file_exists()`
- `giveGift` (function) [`modules/win_rootkit/win_ring3_rootkit.c:475`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L475) `BOOL giveGift()`
- `handle_client` (function) [`modules/win_rootkit/win_ring3_rootkit.c:526`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L526) `DWORD WINAPI handle_client(LPVOID client_socket)`
- `monitor_shell` (function) [`modules/win_rootkit/win_ring3_rootkit.c:755`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L755) `DWORD WINAPI monitor_shell(LPVOID data)`
- `main` (function) [`modules/win_rootkit/win_ring3_rootkit.c:865`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.c#L865) `int main()`

## modules/win_rootkit/win_ring3_rootkit.cpp
- `get_username_from_pid` (function) [`modules/win_rootkit/win_ring3_rootkit.cpp:42`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.cpp#L42) `char* get_username_from_pid(DWORD pid)`
- `should_hide_pid` (function) [`modules/win_rootkit/win_ring3_rootkit.cpp:65`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.cpp#L65) `int should_hide_pid(const char* pid)`
- `hook_FindFirstFile` (function) [`modules/win_rootkit/win_ring3_rootkit.cpp:75`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.cpp#L75) `HANDLE WINAPI hook_FindFirstFile(CONST char* path, WIN32_FIND_DATA* find_data)`
- `hook_CreateFile` (function) [`modules/win_rootkit/win_ring3_rootkit.cpp:85`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.cpp#L85) `HANDLE WINAPI hook_CreateFile(CONST char* path, DWORD access, DWORD share, LPSECURITY_ATTRIBUTES ...`
- `DllMain` (function) [`modules/win_rootkit/win_ring3_rootkit.cpp:94`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/win_rootkit/win_ring3_rootkit.cpp#L94) `BOOL APIENTRY DllMain(HMODULE hModule, DWORD ul_reason_for_call, LPVOID lpReserved)`

## modules/world_model.py
Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/enum.py), [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/logging.py)
Imported by: [`cli/commands/exploit_migrated.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/exploit_migrated.py), [`cli/commands/help_ui.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/help_ui.py), [`cli/commands/mcp_bridge.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/mcp_bridge.py), [`cli/commands/pwn.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/pwn.py), [`cli/ops_commands.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/ops_commands.py), [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2.py), [`modules/exploit_recommender.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/exploit_recommender.py), [`modules/integrations/nuclei_parser.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/integrations/nuclei_parser.py), [`modules/intelligence_engine.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/intelligence_engine.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/killchain.py), [`modules/live_surface.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/live_surface.py), [`modules/operation.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/operation.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/planner.py), [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/playbook_engine.py), [`modules/state_manager.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/state_manager.py), [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/unified_dashboard.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/autonomous_daemon.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/conftest.py), [`tests/integration_autonomous_flow.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/integration_autonomous_flow.py), [`tests/test_autonomous_ops.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_autonomous_ops.py), [`tests/test_core_modules.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_core_modules.py), [`tests/test_killchain_snapshot.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_killchain_snapshot.py), [`tests/test_killchain_unified.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_killchain_unified.py), [`tests/test_killchain_unified_v2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_killchain_unified_v2.py), [`tests/test_moe_rl_swan.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_moe_rl_swan.py), [`tests/test_ops_loot_phase.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_ops_loot_phase.py), [`tests/test_phase1_data_gaps.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_phase1_data_gaps.py), [`tests/test_world_model_extended.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_world_model_extended.py)
- `read_state_dict` (function) [`modules/world_model.py:72`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L72) `def read_state_dict(path)` -- Read a world-model state dict, transparently decrypting at rest.
- `write_state_dict` (function) [`modules/world_model.py:118`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L118) `def write_state_dict(path, data)` -- Atomically write a world-model state dict as plaintext.
- `HostState.rank` (method) [`modules/world_model.py:160`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L160) `def rank(self)`
- `HostState.can_advance_to` (method) [`modules/world_model.py:163`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L163) `def can_advance_to(self, next_state)`
- `NetworkGraph.__init__` (method) [`modules/world_model.py:267`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L267) `def __init__(self)`
- `NetworkGraph.add_relation` (method) [`modules/world_model.py:274`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L274) `def add_relation(self, relation)` -- Add a directed edge.
- `NetworkGraph.neighbors` (method) [`modules/world_model.py:282`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L282) `def neighbors(self, node)` -- Return nodes reachable from *node* in one outbound hop.
- `NetworkGraph.in_degree` (method) [`modules/world_model.py:286`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L286) `def in_degree(self, node)` -- Count edges pointing INTO *node*.
- `NetworkGraph.out_degree` (method) [`modules/world_model.py:290`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L290) `def out_degree(self, node)` -- Count edges leaving *node*.
- `NetworkGraph.degree_centrality` (method) [`modules/world_model.py:294`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L294) `def degree_centrality(self)` -- Return (node, centrality_score) pairs sorted descending by score.
- `NetworkGraph.pivot_candidates` (method) [`modules/world_model.py:309`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L309) `def pivot_candidates(self, top_k)` -- Return the *top_k* highest-centrality nodes as pivot candidates.
- `NetworkGraph.to_dict` (method) [`modules/world_model.py:331`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L331) `def to_dict(self)`
- `NetworkGraph.from_dict` (method) [`modules/world_model.py:348`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L348) `def from_dict(cls, data)`
- `HostEntry.add_service` (method) [`modules/world_model.py:373`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L373) `def add_service(self, svc)`
- `HostEntry.advance` (method) [`modules/world_model.py:377`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L377) `def advance(self, new_state)` -- Advance state only if new_state is the next valid step.
- `HostEntry.to_dict` (method) [`modules/world_model.py:385`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L385) `def to_dict(self)`
- `HostEntry.from_dict` (method) [`modules/world_model.py:397`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L397) `def from_dict(cls, d)`
- `_PhaseDeriver.derive` (method) [`modules/world_model.py:430`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L430) `def derive(self, hosts)`
- `WorldModel.__init__` (method) [`modules/world_model.py:549`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L549) `def __init__(self, path)`
- `WorldModel.add_host` (method) [`modules/world_model.py:565`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L565) `def add_host(self, ip)`
- `WorldModel.reset_host` (method) [`modules/world_model.py:573`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L573) `def reset_host(self, ip)` -- Clear a single host's state back to UNSCANNED for a fresh scan.
- `WorldModel.advance_host` (method) [`modules/world_model.py:583`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L583) `def advance_host(self, ip, new_state)`
- `WorldModel.add_service` (method) [`modules/world_model.py:592`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L592) `def add_service(self, ip, port, name, version, protocol)`
- `WorldModel.add_note` (method) [`modules/world_model.py:609`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L609) `def add_note(self, ip, note)`
- `WorldModel.set_os_hint` (method) [`modules/world_model.py:616`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L616) `def set_os_hint(self, ip, os_hint)` -- Set the operating system hint for a host.
- `WorldModel.get_host` (method) [`modules/world_model.py:630`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L630) `def get_host(self, ip)` -- Return a host entry by IP, or None if not found.
- `WorldModel.get_hosts_summary` (method) [`modules/world_model.py:642`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L642) `def get_hosts_summary(self)` -- Return a mapping of IP -> state for all tracked hosts.
- `WorldModel.add_credential` (method) [`modules/world_model.py:653`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L653) `def add_credential(self, value, host, service)`
- `WorldModel.link_credential_to_success` (method) [`modules/world_model.py:685`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L685) `def link_credential_to_success(self, value, host)` -- Mark a credential as working for a specific host in the graph.
- `WorldModel.link_credential_to_failure` (method) [`modules/world_model.py:706`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L706) `def link_credential_to_failure(self, value, host)` -- Mark a credential as rejected by a specific host in the graph.
- `WorldModel.add_vulnerability` (method) [`modules/world_model.py:736`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L736) `def add_vulnerability(self, description, host, cve, severity)`
- `WorldModel.add_email` (method) [`modules/world_model.py:742`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L742) `def add_email(self, address, host, context)`
- `WorldModel.add_domain` (method) [`modules/world_model.py:748`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L748) `def add_domain(self, domain, host, context)`
- `WorldModel.update_from_findings` (method) [`modules/world_model.py:762`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L762) `def update_from_findings(self, findings)` -- Integrate a list of Finding objects (from obs_parser.ObsParser).
- `WorldModel.consume_policy_facts` (method) [`modules/world_model.py:835`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L835) `def consume_policy_facts(self, facts_path)` -- Ingest structured facts from FactStore's ``policy_facts.json``.
- `WorldModel.add_relation` (method) [`modules/world_model.py:927`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L927) `def add_relation(self, source, target, relation, weight)` -- Add an arbitrary directed relationship to the network graph.
- `WorldModel.pivot_candidates` (method) [`modules/world_model.py:948`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L948) `def pivot_candidates(self, top_k)` -- Return the top_k highest-centrality nodes as pivot candidates.
- `WorldModel.graph_snapshot` (method) [`modules/world_model.py:956`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L956) `def graph_snapshot(self)` -- Return the full network graph as a serialisable dict.
- `WorldModel.get_phase` (method) [`modules/world_model.py:963`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L963) `def get_phase(self)`
- `WorldModel.get_suggested_tools` (method) [`modules/world_model.py:967`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L967) `def get_suggested_tools(self)`
- `WorldModel.to_context_string` (method) [`modules/world_model.py:970`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L970) `def to_context_string(self)` -- Compact, LLM-readable summary of the current engagement state.
- `WorldModel.reload` (method) [`modules/world_model.py:1078`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L1078) `def reload(self)` -- Discard in-memory state and re-read from the persisted file.
- `WorldModel.reset` (method) [`modules/world_model.py:1094`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L1094) `def reset(self)` -- Clear all state and delete the persisted file.
- `WorldModel.snapshot` (method) [`modules/world_model.py:1105`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L1105) `def snapshot(self)` -- Return a plain-dict snapshot (for JSON serialisation).
- `WorldModel.get_world_model` (method) [`modules/world_model.py:1126`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/world_model.py#L1126) `def get_world_model(path)` -- Return (or create) the module-level singleton WorldModel.

## modules/yaml_generator.py
Depends on: [`modules/ai_model.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/ai_model.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/llm_factory.py)
- `YAMLPromptGenerator.__init__` (method) [`modules/yaml_generator.py:18`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yaml_generator.py#L18) `def __init__(self, provider, api_key)`
- `YAMLPromptGenerator.load_payload` (method) [`modules/yaml_generator.py:25`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yaml_generator.py#L25) `def load_payload(self)` -- Carga las variables desde payload.json
- `YAMLPromptGenerator.generate_prompt` (method) [`modules/yaml_generator.py:54`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yaml_generator.py#L54) `def generate_prompt(self, user_request)` -- Genera el prompt para la IA en inglés
- `YAMLPromptGenerator.extract_yaml_from_markdown` (method) [`modules/yaml_generator.py:100`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yaml_generator.py#L100) `def extract_yaml_from_markdown(self, text)` -- Extrae el primer bloque YAML entre ```yaml y ```
- `YAMLPromptGenerator.create_yaml_addon` (method) [`modules/yaml_generator.py:109`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yaml_generator.py#L109) `def create_yaml_addon(self, user_request, output_dir)` -- Genera el YAML y lo guarda en disco
- `YAMLPromptGenerator.main` (method) [`modules/yaml_generator.py:141`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yaml_generator.py#L141) `def main()`

## modules/yara_scanner.py
Imported by: [`cli/commands/postexp_migrated.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/postexp_migrated.py), [`modules/intelligence_engine.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/intelligence_engine.py)
- `YaraScanner.__init__` (method) [`modules/yara_scanner.py:31`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yara_scanner.py#L31) `def __init__(self, rules_dir, auto_compile)`
- `YaraScanner.ensure_directory` (method) [`modules/yara_scanner.py:41`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yara_scanner.py#L41) `def ensure_directory(self)` -- Create the YARA rules directory if it does not exist.
- `YaraScanner.compile_all` (method) [`modules/yara_scanner.py:54`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yara_scanner.py#L54) `def compile_all(self)` -- Compile all .yar files in the rules directory.
- `YaraScanner.scan_file` (method) [`modules/yara_scanner.py:98`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yara_scanner.py#L98) `def scan_file(self, filepath, timeout)` -- Scan a single file with all compiled YARA rules.
- `YaraScanner.target` (method) [`modules/yara_scanner.py:137`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yara_scanner.py#L137) `def target()`
- `YaraScanner.scan_directory` (method) [`modules/yara_scanner.py:187`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yara_scanner.py#L187) `def scan_directory(self, directory, recursive, extensions, max_files)` -- Scan all files in a directory recursively.
- `YaraScanner.add_rule` (method) [`modules/yara_scanner.py:258`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yara_scanner.py#L258) `def add_rule(self, name, content)` -- Add a new YARA rule to the rules directory.
- `YaraScanner.list_rules` (method) [`modules/yara_scanner.py:277`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yara_scanner.py#L277) `def list_rules(self)` -- List all YARA rules in the rules directory.
- `YaraScanner.download_community_rules` (method) [`modules/yara_scanner.py:300`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yara_scanner.py#L300) `def download_community_rules(self)` -- Attempt to download community YARA rules from popular repositories.
- `YaraScanner.ioc_scan` (method) [`modules/yara_scanner.py:328`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yara_scanner.py#L328) `def ioc_scan(self, target_path, iocs)` -- Scan for IOCs (hashes, strings, registry keys) in a file/directory.
- `YaraScanner.create_default_rules` (method) [`modules/yara_scanner.py:371`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/yara_scanner.py#L371) `def create_default_rules()` -- Create a set of default YARA rules for common threats.

## plugins/generate_c_reverse_shell.lua
- `generate_c_reverse_shell` (function) [`plugins/generate_c_reverse_shell.lua:1`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_c_reverse_shell.lua#L1)
- `all` (function) [`plugins/generate_c_reverse_shell.lua:108`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_c_reverse_shell.lua#L108)

## plugins/generate_cleanup_commands.lua
- `generate_cleanup_commands` (function) [`plugins/generate_cleanup_commands.lua:3`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_cleanup_commands.lua#L3)

## plugins/generate_html_payload.lua
- `generate_html_payload` (function) [`plugins/generate_html_payload.lua:1`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_html_payload.lua#L1)

## plugins/generate_lateral_command.lua
- `generate_lateral_command` (function) [`plugins/generate_lateral_command.lua:4`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_lateral_command.lua#L4)

## plugins/generate_linux_asm_reverse_shell.lua
- `generate_linux_asm_reverse_shell` (function) [`plugins/generate_linux_asm_reverse_shell.lua:1`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_linux_asm_reverse_shell.lua#L1)
- `all` (function) [`plugins/generate_linux_asm_reverse_shell.lua:121`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_linux_asm_reverse_shell.lua#L121)

## plugins/generate_linux_raw_shellcode.lua
- `generate_linux_raw_shellcode` (function) [`plugins/generate_linux_raw_shellcode.lua:1`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_linux_raw_shellcode.lua#L1)

## plugins/generate_lolbird.lua
- `write_file` (function) [`plugins/generate_lolbird.lua:4`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_lolbird.lua#L4)
- `read_file` (function) [`plugins/generate_lolbird.lua:12`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_lolbird.lua#L12)
- `xor_hex_string` (function) [`plugins/generate_lolbird.lua:21`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_lolbird.lua#L21)
- `xor_string` (function) [`plugins/generate_lolbird.lua:31`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_lolbird.lua#L31)
- `generate_lolbird_ps1` (function) [`plugins/generate_lolbird.lua:44`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_lolbird.lua#L44)
- `Xor` (function) [`plugins/generate_lolbird.lua:64`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_lolbird.lua#L64)

## plugins/generate_msfvenom_loader.lua
- `execute_command_to_file` (function) [`plugins/generate_msfvenom_loader.lua:2`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_msfvenom_loader.lua#L2)
- `read_file` (function) [`plugins/generate_msfvenom_loader.lua:7`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_msfvenom_loader.lua#L7)
- `hex_to_nasm` (function) [`plugins/generate_msfvenom_loader.lua:18`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_msfvenom_loader.lua#L18)
- `generate_loader` (function) [`plugins/generate_msfvenom_loader.lua:49`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_msfvenom_loader.lua#L49)
- `generate_msfvenom_loader` (function) [`plugins/generate_msfvenom_loader.lua:104`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_msfvenom_loader.lua#L104)

## plugins/generate_msfvenom_loader_windows.lua
- `generate_msfvenom_loader_windows` (function) [`plugins/generate_msfvenom_loader_windows.lua:2`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_msfvenom_loader_windows.lua#L2)

## plugins/generate_reverse_shell.lua
- `generate_reverse_shell` (function) [`plugins/generate_reverse_shell.lua:1`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_reverse_shell.lua#L1)

## plugins/generate_stub.lua
- `write_file` (function) [`plugins/generate_stub.lua:4`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_stub.lua#L4)
- `read_file` (function) [`plugins/generate_stub.lua:12`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_stub.lua#L12)
- `xor_data` (function) [`plugins/generate_stub.lua:21`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_stub.lua#L21)
- `xor_string` (function) [`plugins/generate_stub.lua:30`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_stub.lua#L30)
- `generate_stub_ps1` (function) [`plugins/generate_stub.lua:43`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/generate_stub.lua#L43)

## plugins/init_plugins.lua
- `load_plugin` (function) [`plugins/init_plugins.lua:6`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/init_plugins.lua#L6)

## plugins/kerberos_harvest.lua
- `kerberos_harvest` (function) [`plugins/kerberos_harvest.lua:1`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/kerberos_harvest.lua#L1)

## plugins/lolbas_certutil_download_exec.lua
- `write_file` (function) [`plugins/lolbas_certutil_download_exec.lua:5`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/lolbas_certutil_download_exec.lua#L5)
- `read_file` (function) [`plugins/lolbas_certutil_download_exec.lua:13`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/lolbas_certutil_download_exec.lua#L13)
- `xor_data` (function) [`plugins/lolbas_certutil_download_exec.lua:21`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/lolbas_certutil_download_exec.lua#L21)

## plugins/lolbas_certutil_exe.lua
- `run_msfvenom` (function) [`plugins/lolbas_certutil_exe.lua:2`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/lolbas_certutil_exe.lua#L2)

## plugins/lolbas_wmic_xsl_execution.lua
- `write_file` (function) [`plugins/lolbas_wmic_xsl_execution.lua:4`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/lolbas_wmic_xsl_execution.lua#L4)

## plugins/parse_nmap_with_xmlstarlet.lua
- `parse_nmap_with_xmlstarlet` (function) [`plugins/parse_nmap_with_xmlstarlet.lua:1`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/parse_nmap_with_xmlstarlet.lua#L1)

## plugins/run_nuclei_on_nmap_files.lua
- `run_nuclei_on_nmap_files` (function) [`plugins/run_nuclei_on_nmap_files.lua:1`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/run_nuclei_on_nmap_files.lua#L1)

## plugins/run_python_rev_c2.lua
- `run_python_rev_c2` (function) [`plugins/run_python_rev_c2.lua:2`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/run_python_rev_c2.lua#L2)

## plugins/rundll32_sct_from_url.lua
- `write_file` (function) [`plugins/rundll32_sct_from_url.lua:4`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/rundll32_sct_from_url.lua#L4)
- `read_file` (function) [`plugins/rundll32_sct_from_url.lua:12`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/rundll32_sct_from_url.lua#L12)
- `base64_encode` (function) [`plugins/rundll32_sct_from_url.lua:22`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/rundll32_sct_from_url.lua#L22)
- `generate_sct` (function) [`plugins/rundll32_sct_from_url.lua:58`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/rundll32_sct_from_url.lua#L58)

## plugins/validate_shellcode.lua
- `hex_to_bytes` (function) [`plugins/validate_shellcode.lua:2`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/validate_shellcode.lua#L2)
- `esc_hex_to_bytes` (function) [`plugins/validate_shellcode.lua:21`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/validate_shellcode.lua#L21)
- `hex_list_to_byte_values` (function) [`plugins/validate_shellcode.lua:65`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/validate_shellcode.lua#L65)
- `validate_shellcode` (function) [`plugins/validate_shellcode.lua:81`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/validate_shellcode.lua#L81)

## plugins/visualize_network.lua
- `visualize_network` (function) [`plugins/visualize_network.lua:1`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/plugins/visualize_network.lua#L1)

## poc_tui/app.py
Depends on: [`cli/commands/containers.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/containers.py), [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyown.py)
Imported by: [`poc_tui/__main__.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/__main__.py), [`poc_tui/run.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/run.py), [`poc_tui/test_app.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/test_app.py)
- `ShellBackend.__init__` (method) [`poc_tui/app.py:47`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L47) `def __init__(self, base_dir)`
- `ShellBackend.import_shell_class` (method) [`poc_tui/app.py:53`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L53) `def import_shell_class(self)` -- Import LazyOwnShell in the main thread (required for signal handlers).
- `ShellBackend.start` (method) [`poc_tui/app.py:71`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L71) `def start(self)` -- Instantiate LazyOwnShell (must be called from main thread).
- `ShellBackend.run` (method) [`poc_tui/app.py:83`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L83) `def run(self, cmd)` -- Execute a command and return its captured output.
- `ShellBackend.get_commands` (method) [`poc_tui/app.py:106`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L106) `def get_commands(self)` -- Return {command_name: help_text} from the live shell.
- `ShellBackend.get_aliases` (method) [`poc_tui/app.py:119`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L119) `def get_aliases(self)`
- `ShellBackend.stop` (method) [`poc_tui/app.py:124`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L124) `def stop(self)`
- `DashboardPanel.__init__` (method) [`poc_tui/app.py:140`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L140) `def __init__(self, base_dir)`
- `DashboardPanel.compose` (method) [`poc_tui/app.py:144`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L144) `def compose(self)`
- `DashboardPanel.refresh_data` (method) [`poc_tui/app.py:165`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L165) `def refresh_data(self, backend, cmd_count)` -- Pull latest state from the LIVE shell params (not stale disk file).
- `PluginBrowser.__init__` (method) [`poc_tui/app.py:198`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L198) `def __init__(self)`
- `PluginBrowser.compose` (method) [`poc_tui/app.py:201`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L201) `def compose(self)`
- `PluginBrowser.update_commands` (method) [`poc_tui/app.py:207`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L207) `def update_commands(self, commands)`
- `OutputPanel.__init__` (method) [`poc_tui/app.py:248`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L248) `def __init__(self)`
- `OutputPanel.compose` (method) [`poc_tui/app.py:252`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L252) `def compose(self)`
- `OutputPanel.write_renderable` (method) [`poc_tui/app.py:258`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L258) `def write_renderable(self, renderable)` -- Write a Rich renderable (no markup parsing applied).
- `OutputPanel.write_markup` (method) [`poc_tui/app.py:263`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L263) `def write_markup(self, text)` -- Write a trusted internal string with Rich markup.
- `OutputPanel.append_command` (method) [`poc_tui/app.py:268`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L268) `def append_command(self, cmd)`
- `OutputPanel.append_result` (method) [`poc_tui/app.py:273`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L273) `def append_result(self, text, success)` -- Write real shell output, converting ANSI — never markup-parsed.
- `OutputPanel.append_error` (method) [`poc_tui/app.py:283`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L283) `def append_error(self, text)` -- Write a TUI-side error message (plain, no markup from unsafe text).
- `OutputPanel.append_system` (method) [`poc_tui/app.py:287`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L287) `def append_system(self, text)` -- Write a TUI-side status message.
- `LazyOwnTUI.__init__` (method) [`poc_tui/app.py:394`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L394) `def __init__(self, base_dir)`
- `LazyOwnTUI.compose` (method) [`poc_tui/app.py:405`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L405) `def compose(self)`
- `LazyOwnTUI.on_mount` (method) [`poc_tui/app.py:418`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L418) `def on_mount(self)` -- Start the real cmd2 shell backend.
- `LazyOwnTUI.execute_command` (method) [`poc_tui/app.py:470`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L470) `def execute_command(self, cmd_str)` -- Send command to real cmd2 shell, display captured output.
- `LazyOwnTUI.action_clear_output` (method) [`poc_tui/app.py:539`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L539) `def action_clear_output(self)`
- `LazyOwnTUI.action_tab_complete` (method) [`poc_tui/app.py:544`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L544) `def action_tab_complete(self)`
- `LazyOwnTUI.action_toggle_sidebar` (method) [`poc_tui/app.py:549`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L549) `def action_toggle_sidebar(self)`
- `LazyOwnTUI.action_refresh_dashboard` (method) [`poc_tui/app.py:555`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L555) `def action_refresh_dashboard(self)`
- `LazyOwnTUI.action_quit` (method) [`poc_tui/app.py:561`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L561) `def action_quit(self)` -- Clean shutdown: drop the queue, stop the shell, exit the app.
- `LazyOwnTUI.on_command_submitted` (method) [`poc_tui/app.py:577`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L577) `def on_command_submitted(self, event)`
- `LazyOwnTUI.on_key` (method) [`poc_tui/app.py:586`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L586) `def on_key(self, event)`
- `LazyOwnTUI.main` (method) [`poc_tui/app.py:629`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py#L629) `def main()`

## poc_tui/config.py
Imported by: [`poc_tui/plugin_loader.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/plugin_loader.py)
- `PayloadConfig.reload` (method) [`poc_tui/config.py:21`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/config.py#L21) `def reload(self)` -- Re-read payload.json from disk.
- `PayloadConfig.save` (method) [`poc_tui/config.py:28`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/config.py#L28) `def save(self)` -- Persist current state back to payload.json.
- `PayloadConfig.get` (method) [`poc_tui/config.py:35`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/config.py#L35) `def get(self, key, default)`
- `PayloadConfig.set` (method) [`poc_tui/config.py:38`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/config.py#L38) `def set(self, key, value)`
- `PayloadConfig.keys` (method) [`poc_tui/config.py:41`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/config.py#L41) `def keys(self)`
- `PayloadConfig.items` (method) [`poc_tui/config.py:44`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/config.py#L44) `def items(self)`

## poc_tui/plugin_loader.py
Depends on: [`poc_tui/config.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/config.py)
- `PluginLoader.__init__` (method) [`poc_tui/plugin_loader.py:80`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/plugin_loader.py#L80) `def __init__(self, config, base_dir)`
- `PluginLoader.wrapper` (method) [`poc_tui/plugin_loader.py:106`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/plugin_loader.py#L106) `def wrapper(arg)`
- `PluginLoader.load_all` (method) [`poc_tui/plugin_loader.py:128`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/plugin_loader.py#L128) `def load_all(self)` -- Load yaml addons, lua plugins, and .tool files.
- `PluginLoader.wrapper` (method) [`poc_tui/plugin_loader.py:161`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/plugin_loader.py#L161) `def wrapper(arg)`
- `PluginLoader.wrapper` (method) [`poc_tui/plugin_loader.py:258`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/plugin_loader.py#L258) `def wrapper(arg)`
- `_LuaAppProxy.__init__` (method) [`poc_tui/plugin_loader.py:283`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/plugin_loader.py#L283) `def __init__(self, config)`
- `_LuaAppProxy.params` (method) [`poc_tui/plugin_loader.py:287`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/plugin_loader.py#L287) `def params(self)`
- `_LuaAppProxy.one_cmd` (method) [`poc_tui/plugin_loader.py:290`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/plugin_loader.py#L290) `def one_cmd(self, cmd)`

## poc_tui/run.py
Depends on: [`poc_tui/app.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/app.py)
- `main` (function) [`poc_tui/run.py:9`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/poc_tui/run.py#L9) `def main()`

## readmeneitor.py
- `normalize_trailing_newline` (function) [`readmeneitor.py:74`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/readmeneitor.py#L74) `def normalize_trailing_newline(output_path)` -- Collapse a generated file tail to exactly one newline.
- `load_command_index` (function) [`readmeneitor.py:83`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/readmeneitor.py#L83) `def load_command_index(index_path)` -- Load and parse the command index JSON file.
- `build_command_map` (function) [`readmeneitor.py:104`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/readmeneitor.py#L104) `def build_command_map(index_data)` -- Build a lookup dict from command name to its metadata.
- `extract_docstrings_from_file` (function) [`readmeneitor.py:132`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/readmeneitor.py#L132) `def extract_docstrings_from_file(filepath)` -- Parse a single Python file with AST and extract docstrings of ``do_*`` methods.
- `extract_docstrings_from_dir` (function) [`readmeneitor.py:161`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/readmeneitor.py#L161) `def extract_docstrings_from_dir(dirpath)` -- Recursively scan a directory for Python files and extract all ``do_*`` docstrings.
- `group_commands_by_phase` (function) [`readmeneitor.py:187`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/readmeneitor.py#L187) `def group_commands_by_phase(cmd_map)` -- Group command names by their kill-chain phase.
- `extract_functions_from_file` (function) [`readmeneitor.py:209`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/readmeneitor.py#L209) `def extract_functions_from_file(filepath)` -- Parse a Python file with AST and extract docstrings of public functions.
- `write_utils_md` (function) [`readmeneitor.py:241`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/readmeneitor.py#L241) `def write_utils_md(functions, output_path)` -- Generate UTILS.md with a helper-function reference for `[`utils.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/utils.py)`.
- `write_commands_md` (function) [`readmeneitor.py:276`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/readmeneitor.py#L276) `def write_commands_md(cmd_map, docstrings, groups, output_path)` -- Generate COMMANDS.md with a table of contents and per-phase command reference.
- `convert_to_html` (function) [`readmeneitor.py:343`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/readmeneitor.py#L343) `def convert_to_html(md_path, html_path)` -- Convert the generated Markdown file to HTML using pandoc.
- `main` (function) [`readmeneitor.py:379`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/readmeneitor.py#L379) `def main()` -- Entry point: scan sources, load metadata, and generate reference docs.

## run_topoexploit_agent.sh
- `banner` (function) [`run_topoexploit_agent.sh:29`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/run_topoexploit_agent.sh#L29)
- `start_api` (function) [`run_topoexploit_agent.sh:38`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/run_topoexploit_agent.sh#L38)

## scripts/activate_migrations.py
- `MigrationError.find_migrated_sets` (method) [`scripts/activate_migrations.py:32`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/activate_migrations.py#L32) `def find_migrated_sets()` -- Return paths to all *_migrated.py files using PendingCommandSet.
- `MigrationError.extract_command_names` (method) [`scripts/activate_migrations.py:42`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/activate_migrations.py#L42) `def extract_command_names(migrated_path)` -- Extract do_* method names from a migrated CommandSet file.
- `MigrationError.find_in_lazyown` (method) [`scripts/activate_migrations.py:52`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/activate_migrations.py#L52) `def find_in_lazyown(command_names)` -- Return {name: (start_line, end_line)} for commands in lazyown.py.
- `MigrationError.remove_from_lazyown` (method) [`scripts/activate_migrations.py:62`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/activate_migrations.py#L62) `def remove_from_lazyown(locations, dry_run)` -- Remove the specified do_* methods from lazyown.py.
- `MigrationError.activate_migrated_file` (method) [`scripts/activate_migrations.py:75`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/activate_migrations.py#L75) `def activate_migrated_file(migrated_path, dry_run)` -- Change PendingCommandSet to LazyOwnCommandSet in the migrated file.
- `MigrationError.main` (method) [`scripts/activate_migrations.py:88`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/activate_migrations.py#L88) `def main()`

## scripts/backfill_addon_os_trigger.py
- `classify_os` (function) [`scripts/backfill_addon_os_trigger.py:104`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/backfill_addon_os_trigger.py#L104) `def classify_os(filename)` -- Return a MITRE-platform string for the addon based on filename.
- `known_trigger` (function) [`scripts/backfill_addon_os_trigger.py:121`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/backfill_addon_os_trigger.py#L121) `def known_trigger(name)` -- Return the curated trigger tuple for an addon, or ``()``.
- `render_trigger` (function) [`scripts/backfill_addon_os_trigger.py:127`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/backfill_addon_os_trigger.py#L127) `def render_trigger(trigger)` -- Render the trigger field as inline YAML matching the project style.
- `patch` (function) [`scripts/backfill_addon_os_trigger.py:141`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/backfill_addon_os_trigger.py#L141) `def patch(path)` -- Return the new file content with ``os`` and ``trigger`` inserted.
- `main` (function) [`scripts/backfill_addon_os_trigger.py:175`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/backfill_addon_os_trigger.py#L175) `def main()` -- Walk every addon and rewrite files that need backfilling.

## scripts/check_contract_manifest.py
Imported by: [`tests/test_contract_manifest.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_contract_manifest.py)
- `ManifestConfig.check_manifest` (method) [`scripts/check_contract_manifest.py:176`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/check_contract_manifest.py#L176) `def check_manifest(config)` -- Return the list of documented contracts that are missing on disk.
- `ManifestConfig.main` (method) [`scripts/check_contract_manifest.py:229`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/check_contract_manifest.py#L229) `def main(argv)` -- Run the manifest check and return the process exit code.

## scripts/devtools/command_audit.py
Depends on: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyown.py)
- `AuditConfig.argparser_commands` (method) [`scripts/devtools/command_audit.py:40`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/devtools/command_audit.py#L40) `def argparser_commands(config)` -- Return the command names decorated with ``@with_argparser``.
- `AuditConfig.audit` (method) [`scripts/devtools/command_audit.py:65`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/devtools/command_audit.py#L65) `def audit(config)` -- Run the dispatch and parser audit.
- `AuditConfig.main` (method) [`scripts/devtools/command_audit.py:105`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/devtools/command_audit.py#L105) `def main(argv)` -- Run the audit and return the process exit code.

## scripts/devtools/core_smoke.py
Depends on: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/hardening.py), [`core/payload_schema.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/payload_schema.py), [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/db.py), [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/killchain.py), [`modules/payload_factory.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/payload_factory.py)
- `SmokeConfig.check_surfaces` (method) [`scripts/devtools/core_smoke.py:64`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/devtools/core_smoke.py#L64) `def check_surfaces(config)` -- Return the dotted names that are missing from the imported modules.
- `SmokeConfig.check_calls` (method) [`scripts/devtools/core_smoke.py:81`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/devtools/core_smoke.py#L81) `def check_calls()` -- Exercise a small safe subset of the public API.
- `SmokeConfig.main` (method) [`scripts/devtools/core_smoke.py:118`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/devtools/core_smoke.py#L118) `def main()` -- Run the smoke check and return the process exit code.

## scripts/generate_sbom.py
- `parse_requirement` (function) [`scripts/generate_sbom.py:25`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/generate_sbom.py#L25) `def parse_requirement(line)` -- Split one requirements line into (name, pinned_version|None).
- `collect_components` (function) [`scripts/generate_sbom.py:37`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/generate_sbom.py#L37) `def collect_components(with_ml)` -- Parse requirements files into CycloneDX components, deduplicated.
- `project_version` (function) [`scripts/generate_sbom.py:68`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/generate_sbom.py#L68) `def project_version()` -- Read the package version from pyproject.toml.
- `build_sbom` (function) [`scripts/generate_sbom.py:74`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/generate_sbom.py#L74) `def build_sbom(with_ml)` -- Assemble the CycloneDX document.
- `main` (function) [`scripts/generate_sbom.py:92`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/generate_sbom.py#L92) `def main()` -- CLI entry point.

## scripts/journal.py
Imported by: [`scripts/read_journal.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/read_journal.py), [`tests/test_journal.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_journal.py)
- `JournalConfig.from_git_remote` (method) [`scripts/journal.py:71`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/journal.py#L71) `def from_git_remote(cls, remote, category)` -- Build a config from the ``origin`` remote of the current checkout.
- `Journal.repo_id` (method) [`scripts/journal.py:184`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/journal.py#L184) `def repo_id(self)` -- The GraphQL node id of the repository.
- `Journal.category_id` (method) [`scripts/journal.py:192`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/journal.py#L192) `def category_id(self)` -- The GraphQL node id of the journal category.
- `Journal.post` (method) [`scripts/journal.py:206`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/journal.py#L206) `def post(self, title, body)` -- Create a journal entry and return its number, url, and title.
- `Journal.entries` (method) [`scripts/journal.py:223`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/journal.py#L223) `def entries(self, limit)` -- Return the most recently updated journal entries.
- `Journal.main` (method) [`scripts/journal.py:264`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/journal.py#L264) `def main(argv)` -- Run the journal CLI and return the process exit code.

## scripts/migrate_commandsets.py
- `merge_phase` (function) [`scripts/migrate_commandsets.py:117`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/migrate_commandsets.py#L117) `def merge_phase(phase, dry_run)` -- Merge one phase's migrated methods into its clean file.
- `main` (function) [`scripts/migrate_commandsets.py:158`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/migrate_commandsets.py#L158) `def main()`

## scripts/migrate_lazyown.py
Imported by: [`tests/test_migrate_lazyown_generator.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_migrate_lazyown_generator.py)
- `extract_method` (function) [`scripts/migrate_lazyown.py:88`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/migrate_lazyown.py#L88) `def extract_method(source, node)` -- Return the raw source text of a function definition.
- `rewrite_globals` (function) [`scripts/migrate_lazyown.py:96`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/migrate_lazyown.py#L96) `def rewrite_globals(method_source)` -- Replace bare module-global names with ``self.params[...]``.
- `build_migrated_module` (function) [`scripts/migrate_lazyown.py:124`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/migrate_lazyown.py#L124) `def build_migrated_module(phase, category, methods)` -- Return the source text of a migrated ``CommandSet`` module.
- `main` (function) [`scripts/migrate_lazyown.py:173`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/migrate_lazyown.py#L173) `def main()`

## scripts/mutate.sh
- `runners` (function) [`scripts/mutate.sh:29`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/mutate.sh#L29)
- `changed_sources` (function) [`scripts/mutate.sh:33`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/mutate.sh#L33)
- `usage` (function) [`scripts/mutate.sh:40`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/mutate.sh#L40)

## scripts/publish_wiki.sh
- `log` (function) [`scripts/publish_wiki.sh:37`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/publish_wiki.sh#L37)
- `fail` (function) [`scripts/publish_wiki.sh:38`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/publish_wiki.sh#L38)
- `write_home` (function) [`scripts/publish_wiki.sh:58`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/publish_wiki.sh#L58)
- `write_installation` (function) [`scripts/publish_wiki.sh:92`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/publish_wiki.sh#L92)
- `write_c2_api` (function) [`scripts/publish_wiki.sh:150`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/publish_wiki.sh#L150)
- `write_plugins` (function) [`scripts/publish_wiki.sh:174`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/publish_wiki.sh#L174)
- `write_sidebar` (function) [`scripts/publish_wiki.sh:188`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/publish_wiki.sh#L188)
- `write_footer` (function) [`scripts/publish_wiki.sh:207`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/publish_wiki.sh#L207)

## scripts/read_journal.py
Depends on: [`scripts/journal.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/journal.py)
- `main` (function) [`scripts/read_journal.py:29`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/read_journal.py#L29) `def main(argv)` -- Print the recent journal entries and return the process exit code.

## scripts/smoke_onboarding.sh
- `check` (function) [`scripts/smoke_onboarding.sh:8`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/smoke_onboarding.sh#L8)

## scripts/sync_doc_stats.py
- `canonical_command_count` (function) [`scripts/sync_doc_stats.py:87`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/sync_doc_stats.py#L87) `def canonical_command_count(root)` -- Read the canonical command count from the committed command index.
- `project_version` (function) [`scripts/sync_doc_stats.py:100`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/sync_doc_stats.py#L100) `def project_version(root)` -- Read the package version from pyproject.toml, ``0.0.0`` when absent.
- `measure_stats` (function) [`scripts/sync_doc_stats.py:109`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/sync_doc_stats.py#L109) `def measure_stats(root)` -- Measure every published count from the live tree.
- `render` (function) [`scripts/sync_doc_stats.py:136`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/sync_doc_stats.py#L136) `def render(template, stats)` -- Format one replacement template with the measured stats.
- `sync` (function) [`scripts/sync_doc_stats.py:141`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/sync_doc_stats.py#L141) `def sync(check, stats, root)` -- Apply or verify every replacement; return the list of stale spots.
- `main` (function) [`scripts/sync_doc_stats.py:165`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/sync_doc_stats.py#L165) `def main()` -- CLI entry point.

## scripts/top_tier_check.py
- `fail` (function) [`scripts/top_tier_check.py:23`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/top_tier_check.py#L23) `def fail(message)`
- `ok` (function) [`scripts/top_tier_check.py:28`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/top_tier_check.py#L28) `def ok(message)`
- `count_cli_commands` (function) [`scripts/top_tier_check.py:32`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/top_tier_check.py#L32) `def count_cli_commands()`
- `count_mcp_tools` (function) [`scripts/top_tier_check.py:43`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/top_tier_check.py#L43) `def count_mcp_tools()`
- `count_addons` (function) [`scripts/top_tier_check.py:48`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/top_tier_check.py#L48) `def count_addons()`
- `check_versions` (function) [`scripts/top_tier_check.py:52`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/top_tier_check.py#L52) `def check_versions()`
- `check_doc_counts` (function) [`scripts/top_tier_check.py:70`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/top_tier_check.py#L70) `def check_doc_counts(commands, mcp, addons)`
- `check_tracked_secrets` (function) [`scripts/top_tier_check.py:81`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/top_tier_check.py#L81) `def check_tracked_secrets()`
- `check_release_inputs` (function) [`scripts/top_tier_check.py:108`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/top_tier_check.py#L108) `def check_release_inputs()`
- `main` (function) [`scripts/top_tier_check.py:116`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/top_tier_check.py#L116) `def main()`

## scripts/update_apt_atomic_ids.py
- `build_technique_index` (function) [`scripts/update_apt_atomic_ids.py:22`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/update_apt_atomic_ids.py#L22) `def build_technique_index(atomics_path)` -- Map technique_id -> list of {atomic_id, name, description}.
- `update_playbooks` (function) [`scripts/update_apt_atomic_ids.py:46`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/update_apt_atomic_ids.py#L46) `def update_playbooks(index, playbook_dir)`

## scripts/validate_agent_contract.sh
- `pass` (function) [`scripts/validate_agent_contract.sh:23`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/validate_agent_contract.sh#L23)
- `fail` (function) [`scripts/validate_agent_contract.sh:27`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/validate_agent_contract.sh#L27)
- `check` (function) [`scripts/validate_agent_contract.sh:32`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/validate_agent_contract.sh#L32)
- `check_no_hardcoded_passwords` (function) [`scripts/validate_agent_contract.sh:59`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/validate_agent_contract.sh#L59) -- -- No hardcoded credentials outside payload.json --- Pentest help-text, doc placeholders (<...>), template vars ({{...
- `check_no_hardcoded_wordlists` (function) [`scripts/validate_agent_contract.sh:74`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/scripts/validate_agent_contract.sh#L74) -- -- No hardcoded wordlist paths outside payload.json --- Help-text examples, docstrings and filesystem hints are...

## skills/aci_planner.py
Depends on: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/logging.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/modules/logging_config.py)
Imported by: [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py), [`tests/test_aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/tests/test_aci_planner.py)
- `AttackPhase.to_dict` (method) [`skills/aci_planner.py:171`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L171) `def to_dict(self)` -- Serialize to dict for JSON persistence.
- `AttackPhase.from_dict` (method) [`skills/aci_planner.py:176`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L176) `def from_dict(cls, d)` -- Deserialize from dict.
- `ACIPlan.active_phase` (method) [`skills/aci_planner.py:199`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L199) `def active_phase(self)` -- Return the first phase that is active or pending.
- `ACIPlan.completion_pct` (method) [`skills/aci_planner.py:207`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L207) `def completion_pct(self)` -- Percentage of phases that are done or skipped.
- `ACIPlan.to_dict` (method) [`skills/aci_planner.py:214`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L214) `def to_dict(self)` -- Serialize to dict for JSON persistence.
- `ACIPlan.from_dict` (method) [`skills/aci_planner.py:221`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L221) `def from_dict(cls, d)` -- Deserialize from dict.
- `ACIPlanner.__init__` (method) [`skills/aci_planner.py:461`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L461) `def __init__(self, api_key, objectives_file, plan_file)`
- `ACIPlanner.plan` (method) [`skills/aci_planner.py:471`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L471) `def plan(self, goal, phase_filter)` -- Decompose *goal* into an ACIPlan, inject objectives, persist.
- `ACIEngine.__init__` (method) [`skills/aci_planner.py:604`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L604) `def __init__(self, api_key, plan_file, objectives_file, history_file, replan_threshold)`
- `ACIEngine.status` (method) [`skills/aci_planner.py:618`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L618) `def status(self)` -- Return a structured status dict for the active plan.
- `ACIEngine.should_replan` (method) [`skills/aci_planner.py:658`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L658) `def should_replan(self, plan)` -- Return True when the plan is stalled and a replan is warranted.
- `ACIEngine.replan` (method) [`skills/aci_planner.py:671`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L671) `def replan(self, reason)` -- Generate a new set of objectives for blocked/remaining phases.
- `ACIEngine.complete` (method) [`skills/aci_planner.py:741`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L741) `def complete(self)` -- Mark the active plan as completed and archive it.
- `ACIReflector.__init__` (method) [`skills/aci_planner.py:797`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L797) `def __init__(self, lessons_file)`
- `ACIReflector.reflect` (method) [`skills/aci_planner.py:800`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L800) `def reflect(self, plan)` -- Analyse *plan* and generate lessons.
- `ACIReflector.mcp_aci_plan` (method) [`skills/aci_planner.py:865`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L865) `def mcp_aci_plan(goal, target, scope, domain, os_hint, phase_filter)` -- Plan an engagement goal and return a JSON summary.
- `ACIReflector.mcp_aci_status` (method) [`skills/aci_planner.py:923`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L923) `def mcp_aci_status()` -- Return live status of the active ACI plan as JSON.
- `ACIReflector.mcp_aci_replan` (method) [`skills/aci_planner.py:940`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L940) `def mcp_aci_replan(reason)` -- Force adaptive replanning of the active ACI plan.
- `ACIReflector.main` (method) [`skills/aci_planner.py:1003`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/aci_planner.py#L1003) `def main(argv)` -- Entry point for CLI usage.


Next: [API_p16.md](Agent-API_p16)
