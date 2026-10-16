# Project Memory

> Cross-session context for agents. Sections 1-6 are regenerated from the source tree with zero LLM tokens: declared rules are quoted verbatim with `file:line`, measured baselines come from the scan. Section 7 is written by agents and humans and is preserved across rebuilds.

Generated from 1037 files at commit `146a52570ef7`. Read this first, then [`readmenator-wiki/index.md`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/readmenator-wiki/index.md), then `readmenator . ask "<question>"` for anything specific.

## 1. Purpose and domain

- What it is: curl -fsSL https://raw.githubusercontent.com/grisuno/LazyOwn/main/bootstrap.sh -o /tmp/bootstrap.sh \ ([`README.md:17`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/README.md#L17))
- Domain vocabulary (term, files): `command` (422), `modules` (399), `lazy` (393), `file` (373), `all` (370), `not` (357), `own` (345), `path` (340), `one` (334), `cli` (333), `run` (332), `json` (324), `name` (317), `without` (312), `set` (299)
- Subsystem `cli/commands`: 157 files, core [`utils.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/utils.py): Author: Gris Iscomeback Email: grisiscomeback[at]gmail[dot]com Creation date: 09/06/2024...
- Subsystem `modules: lazyc2`: 128 files, core [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/lazyc2.py): is_insecure_credential: Check for weak or default credentials
- Subsystem `cli`: 113 files, core [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/lazyown.py): lazyown  Author: Gris Iscomeback Email: grisiscomeback at gmail dot com Creation Date...
- Subsystem `modules: autonomous_daemon`: 108 files, core [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/autonomous_daemon.py): skills/autonomous_daemon.py — LazyOwn Autonomous Execution Daemon
- Subsystem `modules: lazy_loop`: 67 files, core [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/lazy_loop.py): Lazy autonomous loop for LazyOwn.
- Subsystem `lazygui/panels`: 54 files, core [`lazygui/services/teamserver_backend.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/lazygui/services/teamserver_backend.py): Teamserver backend with Socket.IO real-time and full HTTP API coverage.
- Subsystem `skills/claude_md_orchestrator`: 37 files, core [`static/js/xterm.js`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/static/js/xterm.js)
- Subsystem `static/js`: 28 files, core [`static/js/html2pdf.bundle.min.js`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/static/js/html2pdf.bundle.min.js): o: 3.
- Business rules that the code cannot show live in section 7: record them there.

## 2. Workflow

Detected commands:
- `python -m pytest -q` (pyproject.toml)
- `lazyown --help` (pyproject.toml [project.scripts])
- `make help` (Makefile)
- `CI workflow agent-contract.yml` (.github/workflows/agent-contract.yml)
- `CI workflow attack_surface_scan.yml` (.github/workflows/attack_surface_scan.yml)
- `CI workflow audit.yml` (.github/workflows/audit.yml)
- `CI workflow bootstrap-smoke.yml` (.github/workflows/bootstrap-smoke.yml)
- `CI workflow ci.yml` (.github/workflows/ci.yml)
- `CI workflow codacy.yml` (.github/workflows/codacy.yml)
- `CI workflow docker-build.yml` (.github/workflows/docker-build.yml)
- `CI workflow docker-smoke.yml` (.github/workflows/docker-smoke.yml)
- `CI workflow docs-drift.yml` (.github/workflows/docs-drift.yml)

Session protocol:
1. Start: read this file, then `readmenator . fresh` (exit 1 means run `readmenator . --rebuild`).
2. Orient: [`readmenator-wiki/index.md`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/readmenator-wiki/index.md); for a question use `readmenator . ask "<question>"` (local = entities + sources, `--global` = community reports).
3. Before editing a file: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`.
4. After the change: run the tests above, then `readmenator . --rebuild` so the maps, wiki, and this file stay true.
5. End: record decisions, business rules, and gotchas with `readmenator . remember "<note>" --kind decision`.

## 3. Rules and constraints

Declared:
- [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/core/hardening.py): Centralized security primitives — `safe_subprocess_run`, `safe_clipboard_copy`, `set_sshpass_env`, `escape_html_content`, `safe_path_join`, `validate_host`, `validate_network_cidr`, `validate_port_spec`, `require_encryption_key`, `defused_xml_parse`, `sanitize_filename`. ([`AGENTS.md:74`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/AGENTS.md#L74))
- [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/core/safe_exec.py): Safe command execution — `safe_system`, `safe_run_argv`, `safe_run_shell`, `safe_clear_screen`, `validate_url`, `safe_git_clone`, `safe_ip_show`, `safe_find_tool`, `safe_file_read`. ([`AGENTS.md:75`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/AGENTS.md#L75))
- `cli/commands/`: CommandSets for **db_***, **search/use/back**, **generate**, **resource** — auto-registered at boot. ([`AGENTS.md:76`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/AGENTS.md#L76))
- Start every session on `dev`, but SYNC it with `main` first: `git fetch origin main dev && git checkout dev && git merge --ff-only origin/main || git merge --no-edit origin/main`. Verify with `git merge-base --is-ancestor origin/main HEAD`. Never work on a stale `dev`. ([`AGENTS.md:195`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/AGENTS.md#L195))
- Never commit directly to `main` or `pp`. ([`AGENTS.md:196`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/AGENTS.md#L196))
- Feature branches: `feature/<description>` cut from `dev`. ([`AGENTS.md:197`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/AGENTS.md#L197))
- Hotfix branches: `hotfix/<description>` cut from `main`, then back-merge to `pp` and `dev`. ([`AGENTS.md:198`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/AGENTS.md#L198))
- When instructed to release, create a PR from `dev` to `pp` (or `pp` to `main`) and request human approval. ([`AGENTS.md:199`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/AGENTS.md#L199))
- Extend `base.html`, `{% include %}` partials. ([`CLAUDE.md:254`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L254))
- Mark `|safe` only when you produced the HTML. ([`CLAUDE.md:255`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L255))
- Filenames match `validate_template_name`: `^[a-zA-Z0-9_-]+\.html$`. ([`CLAUDE.md:256`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L256))
- Use the [Issues tab](https://github.com/grisuno/LazyOwn/issues) for bugs and feature requests. ([`CONTRIBUTING.md:58`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CONTRIBUTING.md#L58))
- For **security vulnerabilities**, please report them responsibly (contact the maintainer privately if possible). ([`CONTRIBUTING.md:59`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CONTRIBUTING.md#L59))

Measured baseline:
- Security findings at medium or above: 0 (see [`readmenator-agent/SECURITY.md`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/readmenator-agent/SECURITY.md)); do not add new ones.
- Dependency cycles: 56; layer violations: 67 (see [`readmenator-agent/GOTCHAS.md`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/readmenator-agent/GOTCHAS.md)).

## 4. Style norms

Declared:
- One class `LazyOwnShell(cmd2.Cmd)`. Subclass `CommandSet` only when meaningfully orthogonal. ([`CLAUDE.md:191`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L191))
- Methods `do_<name>(self, line)`; docstring = `help <name>`. ([`CLAUDE.md:192`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L192))
- Args: `@with_argparser(parser)` for non-trivial; `@with_argument_list` for simple split. ([`CLAUDE.md:193`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L193))
- `@with_category('Recon')` etc. — keep existing names. ([`CLAUDE.md:194`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L194))
- Aliases: `aliases` dict at class level; payload-derived aliases use class-body `f""` (refresh on shell restart). ([`CLAUDE.md:195`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L195))
- `self.params` mirrors [`payload.json`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/payload.json). Write back via `do_assign`/`do_set` only. ([`CLAUDE.md:196`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L196))
- [About coordinated disclosure of security vulnerabilities](https://docs.github.com/en/code-security/security-advisories/about-coordinated-disclosure-of-security-vulnerabilities) ([`SECURITY.md:40`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/SECURITY.md#L40))
- [About repository security advisories](https://docs.github.com/en/code-security/security-advisories/about-repository-security-advisories) ([`SECURITY.md:41`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/SECURITY.md#L41))

Measured baseline:
- py: 908 files, 17792 symbols; docstrings on 54% of symbols; functions snake_case (99%); types PascalCase (100%); median file 229 lines, max 12887.
- sh: 62 files, 204 symbols; docstrings on 41% of symbols; functions snake_case (100%); median file 78 lines, max 1539.
- lua: 26 files, 45 symbols; docstrings on 0% of symbols; functions snake_case (98%); median file 72 lines, max 261.
- js: 21 files, 1606 symbols; docstrings on 49% of symbols; functions snake_case (46%); types PascalCase (26%); median file 6 lines, max 9358.
- Tests: 275 files under ., modules, poc_tui; follow the existing naming (e.g. `test_lazyencoder_decoder.py`).

## 5. Minimum deliverables

Declared:
- **English only.** Identifiers, strings, logs, docstrings. Translate Spanish remnants when you touch them. ([`CLAUDE.md:336`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L336))
- **No comments.** Self-explanatory names + docstrings. Single-line note OK for non-obvious constraint or CVE ref. ([`CLAUDE.md:337`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L337))
- **No emojis** in code/logs/docs unless operator asked. Banner ASCII art OK. ([`CLAUDE.md:338`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L338))
- **Docstrings on every public function/class**: ([`CLAUDE.md:339`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L339))
- **No magic numbers** — constants in `class Config` (shared) or `UPPER_SNAKE_CASE` module-level. ([`CLAUDE.md:352`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L352))
- **No hardcoded paths/ports/IPs/wordlists/creds** — [`payload.json`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/payload.json) if reused, module constant if local. ([`CLAUDE.md:353`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L353))
- **S**: one reason to change per class/fn. ([`CLAUDE.md:355`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L355))
- **O**: extend via new addon/MCP tool/selector — don't edit hot paths. ([`CLAUDE.md:356`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L356))
- **L**: new selector honours `BaseSelector.suggest()` contract. ([`CLAUDE.md:357`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L357))
- **I**: small role-specific protocols (recon/exploit/cred/lateral/privesc). ([`CLAUDE.md:358`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L358))
- **D**: orchestration depends on `LLMBackend`/`MemoryStore`/`Selector` abstractions, not Groq/ChromaDB directly. ([`CLAUDE.md:359`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L359))
- **Consistency beats novelty** — when two patterns fit, pick the one already used. ([`CLAUDE.md:360`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L360))
- **No partial implementations** — end-to-end (CLI ↔ payload.json ↔ MCP ↔ `sessions/` artefact) or not merged. ([`CLAUDE.md:361`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L361))
- **No backwards-compat shims** for unshipped code — just change it. ([`CLAUDE.md:362`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L362))
- **Every new directory gets a README** (see §2 rules). No exceptions. ([`CLAUDE.md:363`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L363))
- **Boy-scout law (tech debt).** When a fix / refactor / new feature uncovers tech debt or a vulnerability that can be addressed **without breaking public surface or shipped behaviour**, address it in the same change and call it out in the PR body. Plan with `/graphify` first so the blast radius is understood — never refactor blindly. If the cleanup is unsafe within the change, open a follow-up task; do **not** silently leave the broken window. ([`CLAUDE.md:364`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L364))
- **Smart consolidation (DRY+SOLID).** When two or more code paths duplicate logic (~10 LOC or one decision tree), consolidate into a single class/function honouring SOLID. Shared values go to `class Config` / [`payload.json`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/payload.json) if globally reused, module-level `UPPER_SNAKE_CASE` if local. Refactor must keep every existing call site working and ship with tests that pin behaviour **before** the move. No silent simplifications — feature parity is mandatory. ([`CLAUDE.md:365`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L365))
- **Tests trend to 100%.** Every change ships with tests. If a touched module gains testable code, the change must raise coverage, not lower it. `pytest -q` must stay green. No `skip` / `xfail` without an issue link in the same PR. ([`CLAUDE.md:366`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L366))
- **Docs follow code.** When a public surface (CLI verb, MCP tool, payload key, blueprint route, addon schema) is added or renamed, update the matching `docs/<topic>.md` and regenerate [`COMMANDS.md`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/COMMANDS.md) / [`UTILS.md`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/UTILS.md) via `python3 readmeneitor.py lazyown.py` and `python3 readmeneitor.py utils.py`. Missing or empty docstrings on new public API block merge. Extend [`readmeneitor.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/readmeneitor.py) itself when a new source file deserves auto-generated reference docs. ([`CLAUDE.md:367`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CLAUDE.md#L367))
- **Code Quality**: Code must be clean, readable, and follow project conventions. ([`CONTRIBUTING.md:46`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CONTRIBUTING.md#L46))
- **Tests**: Ensure all tests pass and new tests have been added for introduced changes. ([`CONTRIBUTING.md:47`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CONTRIBUTING.md#L47))
- **Documentation**: Significant changes must be well documented. ([`CONTRIBUTING.md:48`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CONTRIBUTING.md#L48))
- Fork the repository ([`CONTRIBUTING.md:62`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CONTRIBUTING.md#L62))
- Create a feature branch (`git checkout -b feature/amazing-feature`) ([`CONTRIBUTING.md:63`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CONTRIBUTING.md#L63))
- Make your changes ([`CONTRIBUTING.md:64`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CONTRIBUTING.md#L64))
- Ensure the code follows the existing style ([`CONTRIBUTING.md:65`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CONTRIBUTING.md#L65))
- Test your changes thoroughly ([`CONTRIBUTING.md:66`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CONTRIBUTING.md#L66))
- Submit a Pull Request with a clear description ([`CONTRIBUTING.md:67`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/CONTRIBUTING.md#L67))

Measured baseline:
- Tests pass: `python -m pytest -q`.
- Docstring coverage stays at or above 52%.
- No new security findings at medium or above (current: 0).
- No new dependency cycles (current: 56).
- Files stay under 300 lines where possible (`readmenator . lint`).
- Docs refreshed: `readmenator . --rebuild`, and decisions recorded in section 7.

## 6. Risks to respect

- God nodes (changes ripple widely): [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/core/logging.py), [`utils.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/utils.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/lazyown_mcp.py), [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/cli/commands/_base.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/lazy_loop.py)
- Hotspots (complex and central): [`static/js/html2pdf.bundle.min.js`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/static/js/html2pdf.bundle.min.js), [`static/js/3d-force-graph-1.73.4.min.js`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/static/js/3d-force-graph-1.73.4.min.js), [`skills/mcp_generated_tools.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/mcp_generated_tools.py), [`static/js/vis-network-9.1.2.min.js`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/static/js/vis-network-9.1.2.min.js), [`static/js/vis-network.min.js`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/static/js/vis-network.min.js)
- Cycle: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/atomic_exploit_bridge.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/lazy_intel.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/lazy_loop.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/loop_ai_bridge.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/lazyown_mcp.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/autonomous_exploit_engine.py) -> [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/atomic_exploit_bridge.py)
- Cycle: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/atomic_exploit_bridge.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/lazy_intel.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/lazy_loop.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/loop_ai_bridge.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/lazyown_mcp.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/autonomous_exploit_engine.py) -> [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/atomic_exploit_bridge.py)
- Cycle: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/atomic_exploit_bridge.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/lazy_intel.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/lazy_loop.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/loop_ai_bridge.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/lazyown_mcp.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/autonomous_exploit_engine.py) -> [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/atomic_exploit_bridge.py)
- Cycle: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/atomic_exploit_bridge.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/lazy_intel.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/lazy_loop.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/loop_ai_bridge.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/lazyown_mcp.py) -> [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/autonomous_exploit_engine.py) -> [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/atomic_exploit_bridge.py)
- Cycle: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/atomic_exploit_bridge.py) -> [`modules/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/lazy_intel.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/lazy_loop.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/loop_ai_bridge.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/skills/lazyown_mcp.py) -> [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/modules/atomic_exploit_bridge.py)
- Full blast radius: [`readmenator-agent/GOTCHAS.md`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/readmenator-agent/GOTCHAS.md); findings: [`readmenator-agent/SECURITY.md`](https://github.com/grisuno/LazyOwn/blob/146a52570ef792d1ec01ec4d3709b0c159990e47/readmenator-agent/SECURITY.md).

## 7. Session log (preserved across rebuilds)

Append with `readmenator . remember "<note>" --kind <kind>` (kinds: business, decision, rule, workflow, style, deliverable, gotcha, todo, note) or the MCP tool `readmenator.remember`. Record business rules, decisions and their reasons, workflow changes, and anything the next session must not rediscover.

<!-- readmenator:memory:notes:begin -->
<!-- readmenator:memory:notes:end -->
